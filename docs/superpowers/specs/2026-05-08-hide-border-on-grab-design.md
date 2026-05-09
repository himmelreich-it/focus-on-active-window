# Hide Border During Window Grab — Design

## Problem

The active-window border is a separate `St.Bin` actor parented to
`global.window_group` and positioned absolutely at the focused window's
`frame_rect`. During an interactive drag, mutter updates the window actor's
position smoothly, while the border re-syncs from `frame_rect` via
`position-changed`/`size-changed` with a 12 ms debounce
(`lib/borderManager.js:526`). The result: the border visibly lags one or two
frames behind the window during a drag — "drags along" instead of staying
flush.

## Goal

Let the user hide the border for the duration of an interactive
move and/or resize, restoring it the moment the grab ends. Default behavior
is unchanged (border always visible) — users opt in.

## Non-goals

- Smoothing the border's position-tracking during a drag (out of scope —
  the underlying lag is a property of the absolute-position approach, not
  something we're trying to remove).
- Animations or fades around the hide/show — instant only.
- Changes to inactive-window styling, transient popup borders, or the
  `bind_property` mirroring on the existing border.

## User-facing change

A new row in the **Active Window Border** group of prefs:
**"Hide Border During"** with four options:

- **Always Show** *(default)*
- **Hide on Drag**
- **Hide on Resize**
- **Hide on Drag & Resize**

## Schema

Add one key to
`schemas/org.gnome.shell.extensions.focus-on-active-window.gschema.xml`:

```xml
<key name="border-hide-on-grab" type="s">
  <default>'always-show'</default>
  <summary>Hide Border During Window Grab</summary>
  <description>When to hide the active-window border during interactive
  move/resize operations. Allowed: always-show, drag, resize, both.</description>
</key>
```

Plain string type rather than a `<enum>` block — matches the codebase
(no enums defined today). Validation lives in code: unknown values fall
back to `always-show`.

## Architecture

The change is contained to three files:

| File | Change |
|---|---|
| `schemas/…gschema.xml` | New `border-hide-on-grab` key |
| `lib/borderManager.js` | Grab-op listener on `BorderManager`; new visibility gate on `WindowBorder` |
| `prefs.js` | New `Adw.ComboRow` at the bottom of the Border group |

### `BorderManager` changes

Three new pieces of state:

- `_grabSignalIds` — array of two signal IDs.
- `_isGrabHidden` — boolean, true while a grab matching the user's
  preference is in progress.
- `_grabbedWindow` — `Meta.Window` reference set in `_onGrabBegin` (only
  when we decide to hide), cleared in `_onGrabEnd`. Used to detect the
  rare case where focus moves to the grabbed window mid-drag.

`enable()` connects to mutter's grab signals on `global.display`:

```js
this._grabSignalIds = [
    global.display.connect('grab-op-begin', (_d, win, op) =>
        this._onGrabBegin(win, op)),
    global.display.connect('grab-op-end', (_d, win, op) =>
        this._onGrabEnd(win, op)),
];
```

`disable()` disconnects both and clears the array.

`_onGrabBegin(win, op)` logic:

1. If `!this._currentBorder` or `win !== this._currentBorder._metaWindow`,
   ignore — the grab is on a window we're not bordering.
2. Read `border-hide-on-grab`. If `always-show`, ignore.
3. Classify `op` via `_grabOpKind(op)` returning `'move' | 'resize' | null`:
   - `'move'`: `Meta.GrabOp.MOVING`, `Meta.GrabOp.KEYBOARD_MOVING`.
   - `'resize'`: any of the eight directional `RESIZING_*` ops, plus
     `KEYBOARD_RESIZING_*`. Implementation detail: enumerate the known
     constants defensively (skip any that are `undefined` on the running
     mutter version) so the extension stays portable across GNOME 45+.
   - Anything else: `null`.
4. If the kind matches the preference (`drag` ↔ `'move'`,
   `resize` ↔ `'resize'`, `both` ↔ either), set
   `this._isGrabHidden = true` and call
   `this._currentBorder.setExternallyHidden(true)`.

`_onGrabEnd(_win, _op)` logic:

- If `this._isGrabHidden`: set false and call
  `this._currentBorder?.setExternallyHidden(false)`.
- We don't filter by op or window on end — if we hid it, we always
  restore. Cancellations (Esc) also fire `grab-op-end`, so this is
  correct.

**Focus change mid-grab.** Rare but possible. `_onFocusChanged()` already
destroys and recreates the border. After construction, if `_isGrabHidden`
is true *and* the new focused window matches the window currently being
grabbed (tracked separately as `_grabbedWindow` set in `_onGrabBegin`,
cleared in `_onGrabEnd`), call `setExternallyHidden(true)` on the new
border immediately. Otherwise leave it visible.

### `WindowBorder` changes

New instance state: `_externallyHidden = false` set in `_init`.

New method:

```js
setExternallyHidden(hidden) {
    if (this._externallyHidden === hidden) return;
    this._externallyHidden = hidden;
    if (hidden)
        this.hide();
    else
        this._syncGeometryNow();
}
```

`_syncGeometryNow()` gains one new early-exit gate at the top, alongside
the existing transient-popup gate (`lib/borderManager.js:539`):

```js
if (this._externallyHidden) {
    this.hide();
    return;
}
```

This placement matters: `position-changed` and `size-changed` keep firing
during a drag, each scheduling a `_syncGeometryNow`. Without the gate,
those scheduled syncs would re-show the border mid-drag.

`TransientPopupBorder` is untouched — popups dismiss on grab start, so
they're not exposed to this code path.

### Prefs UI

One new row at the bottom of the existing **Active Window Border** group
in `prefs.js` (after the Border Radius row at line 88):

```js
const VALUES = ['always-show', 'drag', 'resize', 'both'];

const hideOnGrabRow = new Adw.ComboRow({
    title: _('Hide Border During'),
    subtitle: _('Hide the border while the window is being moved or resized'),
    model: Gtk.StringList.new([
        _('Always Show'),
        _('Hide on Drag'),
        _('Hide on Resize'),
        _('Hide on Drag & Resize'),
    ]),
});
borderGroup.add(hideOnGrabRow);

const idx = VALUES.indexOf(settings.get_string('border-hide-on-grab'));
hideOnGrabRow.set_selected(idx >= 0 ? idx : 0);

hideOnGrabRow.connect('notify::selected', () =>
    settings.set_string('border-hide-on-grab',
        VALUES[hideOnGrabRow.get_selected()] ?? 'always-show'));

settings.connect('changed::border-hide-on-grab', () => {
    const i = VALUES.indexOf(settings.get_string('border-hide-on-grab'));
    hideOnGrabRow.set_selected(i >= 0 ? i : 0);
});
```

The third connection keeps the row in sync if the value is changed
externally (`gsettings set …`) while prefs is open. It's disposed
automatically when the prefs window closes.

## Edge cases

| Scenario | Behavior |
|---|---|
| Cancelled drag (Esc) | `grab-op-end` fires; border restored. |
| Keyboard move/resize (Super+F7/F8) | Same `grab-op-begin`/`end` signals; covered with no extra code. |
| Focus changes during drag | New border consults `_isGrabHidden` + `_grabbedWindow` at construction. |
| Settings changed mid-grab | Already-running grab uses the value read at `grab-op-begin`. Next grab uses the new value. |
| Fullscreen/maximized window | Existing fullscreen/maximized gate already hides the border; our gate composes (border just stays hidden). |
| Transient popup open | Popups dismiss on grab start; not reachable. |
| Border disabled (`border-enabled = false`) | `_currentBorder` is null; grab handlers no-op via the null check. |
| Schema value corrupt or missing | Code falls back to `always-show`. |

## Testing strategy

This is a GNOME Shell extension running in a live compositor — no headless
unit harness exists for `St`/`Meta`. Verification is manual, on a real
GNOME 45+ session:

1. **Install & enable** the dev build, restart Shell (X11) or log out/in
   (Wayland).
2. **Default behavior unchanged.** With `border-hide-on-grab=always-show`,
   drag a window — border lags as before (this is the existing behavior;
   we're confirming we didn't accidentally activate the new path).
3. **Drag mode.** Set to *Hide on Drag*. Drag a window — border vanishes
   on drag start, reappears on drop. Resize — border stays visible.
4. **Resize mode.** Set to *Hide on Resize*. Drag — border visible.
   Resize from any edge/corner — border hidden during, restored after.
5. **Both.** Both operations hide the border.
6. **Keyboard ops.** Super+F7 (move) and Super+F8 (resize) trigger the
   same hide/show under the matching preference.
7. **Cancelled drag.** Start drag, press Esc — border restored.
8. **Settings change while open.** Open prefs alongside a window; toggle
   the dropdown; next grab respects the new value.
9. **Disable extension during a grab.** Begin a drag, then disable the
   extension via Extension Manager — no leaked actors, no errors in
   `journalctl --user -f -o cat /usr/bin/gnome-shell`.

## Backwards compatibility

`border-hide-on-grab` defaults to `always-show`, which preserves current
behavior bit-for-bit. Existing users see no change unless they open prefs
and change the setting.
