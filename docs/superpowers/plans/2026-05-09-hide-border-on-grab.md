# Hide Border on Grab Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Allow users to opt-in to hiding the active-window border during interactive move/resize, eliminating the visible drag-along lag.

**Architecture:** Add one GSettings string key (`border-hide-on-grab`) defaulting to `'always-show'` (current behavior). `BorderManager` connects once on `global.display` to `grab-op-begin`/`grab-op-end`, classifies the op as move/resize against the user's preference, and toggles a new `setExternallyHidden()` method on `WindowBorder`. The method gates `_syncGeometryNow()` so re-fired `position-changed` signals during the grab can't accidentally re-show the border. Default behavior preserved bit-for-bit.

**Tech Stack:** GJS (GNOME Shell extension, GNOME 45+), GTK4 + Adw1 for prefs, GSettings, mutter (`Meta.GrabOp`).

**Spec:** `docs/superpowers/specs/2026-05-08-hide-border-on-grab-design.md`

---

## Setup: Dev install (one-time)

The repo lives at `/home/oskar/code/oss/focus-on-active-window/`. To test changes the extension UUID directory must point at the working tree:

```bash
ls ~/.local/share/gnome-shell/extensions/focus-on-active-window@hwaryong.com 2>/dev/null \
  || ln -s /home/oskar/code/oss/focus-on-active-window \
       ~/.local/share/gnome-shell/extensions/focus-on-active-window@hwaryong.com
```

Reload the extension after each code change:
- **X11:** Alt+F2, type `r`, Enter.
- **Wayland:** log out and back in, OR run a nested shell session: `dbus-run-session -- gnome-shell --nested --wayland`.

Live error stream while testing:

```bash
journalctl --user -f -o cat | grep -iE 'focus-on-active-window|gjs|gnome-shell'
```

---

### Task 1: Add the schema key

**Files:**
- Modify: `schemas/org.gnome.shell.extensions.focus-on-active-window.gschema.xml`

- [ ] **Step 1: Add the new key**

Open the schema XML and insert this block immediately before the closing `</schema>` tag (after the existing `inactive-desaturation` key on line 42):

```xml
    <key name="border-hide-on-grab" type="s">
      <default>'always-show'</default>
      <summary>Hide Border During Window Grab</summary>
      <description>When to hide the active-window border during interactive move/resize operations. Allowed values: always-show, drag, resize, both.</description>
    </key>

```

Match the surrounding 4-space indent and keep the trailing blank line so the file's existing formatting is preserved.

- [ ] **Step 2: Compile schemas**

Run:

```bash
glib-compile-schemas /home/oskar/code/oss/focus-on-active-window/schemas/
```

Expected: silent success, produces `schemas/gschemas.compiled` (note the plural — the existing `.gitignore` lists `gschema.compiled` singular which doesn't match; the compiled file should not be committed regardless).

- [ ] **Step 3: Verify the key reads correctly**

```bash
GSETTINGS_SCHEMA_DIR=/home/oskar/code/oss/focus-on-active-window/schemas \
  gsettings get org.gnome.shell.extensions.focus-on-active-window border-hide-on-grab
```

Expected output: `'always-show'`

- [ ] **Step 4: Commit (XML only)**

```bash
cd /home/oskar/code/oss/focus-on-active-window
git add schemas/org.gnome.shell.extensions.focus-on-active-window.gschema.xml
git commit -m "feat(schema): add border-hide-on-grab preference key"
```

Do **not** stage `schemas/gschemas.compiled` — it's a build artifact.

---

### Task 2: Add the externally-hidden gate to WindowBorder

This task adds the visibility-gate infrastructure with no caller. It's a no-op refactor: the extension behaves identically afterwards.

**Files:**
- Modify: `lib/borderManager.js`

- [ ] **Step 1: Initialize the new flag in `WindowBorder._init`**

In `WindowBorder._init` (around line 204-220), find the line `this._needsRestack = true;` (currently line 218). Add a new line immediately after it, with matching 8-space indentation:

```js
        this._externallyHidden = false;
```

- [ ] **Step 2: Add the public toggle method**

Place the following method on the `WindowBorder` class, between `_restack()` (currently lines 572-581) and `destroy()` (currently line 583). Match the existing 4-space class-body indentation:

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

- [ ] **Step 3: Add the gate at the top of `_syncGeometryNow`**

In `WindowBorder._syncGeometryNow()` (currently starting at line 536), find the existing first line `if (!this._metaWindow || !this._windowActor) return;` (line 537). Immediately after it, before the existing `if (this._transientPopups.size > 0)` block, insert:

```js
        if (this._externallyHidden) {
            this.hide();
            return;
        }

```

This placement matters: `position-changed`/`size-changed` keep firing during a grab, each scheduling `_syncGeometryNow`. Without the gate near the top, those scheduled syncs would re-show the border mid-drag.

- [ ] **Step 4: Reload the extension and confirm baseline behavior**

Reload (Alt+F2 → `r` on X11, or restart your session on Wayland). Open a window, focus it. The border must appear exactly as before. Drag the window — it lags as before (still expected; we have not yet wired the listener that calls `setExternallyHidden`). No journal errors.

- [ ] **Step 5: Commit**

```bash
git add lib/borderManager.js
git commit -m "refactor(border): add externally-hidden gate to WindowBorder"
```

---

### Task 3: Wire the grab listener in BorderManager

This task adds the actual grab detection and visibility toggling. After this task the feature works end-to-end via `gsettings` (the prefs UI comes in Task 4).

**Files:**
- Modify: `lib/borderManager.js`

- [ ] **Step 1: Add op-classification helpers near the top of the file**

Find `_collectMenuLikeTypes()` (currently lines 39-47) and `MENU_LIKE_WINDOW_TYPES` (line 49). Immediately after the `MENU_LIKE_WINDOW_TYPES` declaration, add:

```js
function _collectGrabOpsByName(names) {
    const out = new Set();
    for (const name of names) {
        const v = Meta.GrabOp[name];
        if (v !== undefined) out.add(v);
    }
    return out;
}

const MOVE_GRAB_OPS = _collectGrabOpsByName([
    'MOVING',
    'KEYBOARD_MOVING',
]);

const RESIZE_GRAB_OPS = _collectGrabOpsByName([
    'RESIZING_N', 'RESIZING_S', 'RESIZING_E', 'RESIZING_W',
    'RESIZING_NE', 'RESIZING_NW', 'RESIZING_SE', 'RESIZING_SW',
    'KEYBOARD_RESIZING_N', 'KEYBOARD_RESIZING_S',
    'KEYBOARD_RESIZING_E', 'KEYBOARD_RESIZING_W',
    'KEYBOARD_RESIZING_NE', 'KEYBOARD_RESIZING_NW',
    'KEYBOARD_RESIZING_SE', 'KEYBOARD_RESIZING_SW',
    'KEYBOARD_RESIZING_UNKNOWN',
]);

function _grabOpKind(op) {
    if (MOVE_GRAB_OPS.has(op)) return 'move';
    if (RESIZE_GRAB_OPS.has(op)) return 'resize';
    return null;
}
```

The defensive `if (v !== undefined)` filter mirrors the existing `_collectMenuLikeTypes` pattern at lines 39-47 — keeps the extension portable across mutter versions where some `GrabOp` constants may be absent.

- [ ] **Step 2: Add new state to the `BorderManager` constructor**

In `BorderManager` constructor (currently lines 622-628), find the line `this._settingChangedId = null;` (line 626). Add the following lines immediately after it, matching the 8-space indent:

```js
        this._grabSignalIds = [];
        this._isGrabHidden = false;
        this._grabbedWindow = null;
```

- [ ] **Step 3: Connect the grab signals in `BorderManager.enable()`**

In `enable()` (currently lines 631-642), find the block that connects `changed::border-enabled` (lines 637-639). Immediately after that block — before the trailing `this._onFocusChanged();` call (line 641) — add:

```js
        this._grabSignalIds = [
            global.display.connect('grab-op-begin', (_d, win, op) =>
                this._onGrabBegin(win, op)),
            global.display.connect('grab-op-end', (_d, win, op) =>
                this._onGrabEnd(win, op)),
        ];
```

- [ ] **Step 4: Disconnect the grab signals in `BorderManager.disable()`**

In `disable()` (currently lines 644-655), find the `_settingChangedId` cleanup block (lines 649-652). Immediately after it — before the `this._systemSettings = null;` line (line 653) — add:

```js
        for (const id of this._grabSignalIds)
            global.display.disconnect(id);
        this._grabSignalIds = [];
        this._isGrabHidden = false;
        this._grabbedWindow = null;
```

- [ ] **Step 5: Add the two grab handler methods**

Add the following two methods on `BorderManager`. Place them between `disable()` and the existing `_onFocusChanged()` method, matching the 4-space class-body indent:

```js
    _onGrabBegin(win, op) {
        if (!this._currentBorder) return;
        if (win !== this._currentBorder._metaWindow) return;

        const pref = this._settings.get_string('border-hide-on-grab');
        if (pref === 'always-show') return;

        const kind = _grabOpKind(op);
        if (!kind) return;

        const matches =
            (pref === 'drag' && kind === 'move') ||
            (pref === 'resize' && kind === 'resize') ||
            (pref === 'both' && (kind === 'move' || kind === 'resize'));
        if (!matches) return;

        this._isGrabHidden = true;
        this._grabbedWindow = win;
        this._currentBorder.setExternallyHidden(true);
    }

    _onGrabEnd(_win, _op) {
        if (!this._isGrabHidden) return;
        this._isGrabHidden = false;
        this._grabbedWindow = null;
        if (this._currentBorder)
            this._currentBorder.setExternallyHidden(false);
    }

```

`_onGrabEnd` does not filter by op or window — if we previously hid the border, we always restore it. Cancellations (Esc) also fire `grab-op-end`, so this path is correct for both successful drags and cancels.

- [ ] **Step 6: Update `_onFocusChanged` to honor in-progress grabs**

In `_onFocusChanged()` (currently lines 657-674), find the block:

```js
        const windowActor = focusWindow.get_compositor_private();
        if (windowActor) {
            this._currentBorder = new WindowBorder(windowActor, this._settings, this._systemSettings);
        }
```

Replace it with:

```js
        const windowActor = focusWindow.get_compositor_private();
        if (windowActor) {
            this._currentBorder = new WindowBorder(windowActor, this._settings, this._systemSettings);
            if (this._isGrabHidden && this._grabbedWindow === focusWindow)
                this._currentBorder.setExternallyHidden(true);
        }
```

This handles the rare case where focus moves to (or back to) the grabbed window mid-drag and a brand-new `WindowBorder` is constructed during the grab.

- [ ] **Step 7: Reload the extension and run the matrix test**

Reload (Alt+F2 → `r` on X11, or restart your session on Wayland). For each preference value:

```bash
gsettings set org.gnome.shell.extensions.focus-on-active-window border-hide-on-grab 'drag'
```

Drag a focused window: border should vanish on drag start, reappear on drop. Resize from any corner: border stays visible.

```bash
gsettings set org.gnome.shell.extensions.focus-on-active-window border-hide-on-grab 'resize'
```

Drag: border visible. Resize: border hidden during the grab, restored after.

```bash
gsettings set org.gnome.shell.extensions.focus-on-active-window border-hide-on-grab 'both'
```

Both operations hide the border.

```bash
gsettings reset org.gnome.shell.extensions.focus-on-active-window border-hide-on-grab
```

Confirm both operations leave the border visible (current/default behavior).

Watch the journal stream throughout — expect zero errors:

```bash
journalctl --user -f -o cat | grep -iE 'focus-on-active-window|gjs|gnome-shell'
```

- [ ] **Step 8: Cancellation test**

Set `border-hide-on-grab` to `'drag'`. Begin dragging a window, then press Escape (or right-click) to cancel the drag. The border should reappear on cancel.

- [ ] **Step 9: Keyboard ops test**

Set to `'both'`. Press Super+F7 (move) — the cursor enters move mode. Press an arrow key, then Enter to commit. Border should hide while in keyboard-move mode and restore on Enter or Esc. Repeat with Super+F8 for keyboard resize.

- [ ] **Step 10: Disable-during-grab test**

Set to `'drag'`. Begin dragging a window. While still holding, in another terminal:

```bash
gnome-extensions disable focus-on-active-window@hwaryong.com
```

Drop the window. Expected: no shell errors in the journal, no leaked actor (no ghost border anywhere on screen). Re-enable:

```bash
gnome-extensions enable focus-on-active-window@hwaryong.com
```

Border returns on next focus event.

- [ ] **Step 11: Commit**

```bash
git add lib/borderManager.js
git commit -m "feat(border): hide border during interactive grab when configured"
```

---

### Task 4: Add the prefs UI row

**Files:**
- Modify: `prefs.js`

- [ ] **Step 1: Add the ComboRow at the bottom of the Border group**

In `prefs.js`, find the line `borderGroup.add(radiusRow);` (currently line 88). Immediately after it — before the blank line and the `// =====` comment that begins the Inactive Window Style group (line 91) — insert:

```js

        // 1-6. Hide on grab (move/resize)
        const HIDE_ON_GRAB_VALUES = ['always-show', 'drag', 'resize', 'both'];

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

        const initialHideIdx = HIDE_ON_GRAB_VALUES.indexOf(
            settings.get_string('border-hide-on-grab')
        );
        hideOnGrabRow.set_selected(initialHideIdx >= 0 ? initialHideIdx : 0);

        hideOnGrabRow.connect('notify::selected', () => {
            const idx = hideOnGrabRow.get_selected();
            settings.set_string(
                'border-hide-on-grab',
                HIDE_ON_GRAB_VALUES[idx] ?? 'always-show'
            );
        });

        settings.connect('changed::border-hide-on-grab', () => {
            const idx = HIDE_ON_GRAB_VALUES.indexOf(
                settings.get_string('border-hide-on-grab')
            );
            hideOnGrabRow.set_selected(idx >= 0 ? idx : 0);
        });
```

`Adw` and `Gtk` are already imported at the top of `prefs.js` — no new imports needed.

- [ ] **Step 2: Open prefs and verify the row exists**

```bash
gnome-extensions prefs focus-on-active-window@hwaryong.com
```

Inside the **Active Window Border** group, scroll to the bottom — the new "Hide Border During" combo row should appear with four options: *Always Show*, *Hide on Drag*, *Hide on Resize*, *Hide on Drag & Resize*. The current selection should reflect the schema default (*Always Show*) on first open.

- [ ] **Step 3: Cycle through the options and verify gsettings updates**

For each of the four combo selections, in another terminal run:

```bash
gsettings get org.gnome.shell.extensions.focus-on-active-window border-hide-on-grab
```

Expected values per selection: `'always-show'`, `'drag'`, `'resize'`, `'both'`.

- [ ] **Step 4: External-change sync test**

With the prefs window still open, in a terminal:

```bash
gsettings set org.gnome.shell.extensions.focus-on-active-window border-hide-on-grab 'resize'
```

The combo row in the open prefs window should immediately update to *Hide on Resize* without any user interaction.

- [ ] **Step 5: Commit**

```bash
git add prefs.js
git commit -m "feat(prefs): add Hide Border During selector"
```

---

### Task 5: End-to-end verification against the spec

This task runs no code changes — it's a final pass through the spec's testing strategy to confirm everything still hangs together.

- [ ] **Step 1: Reset to default and confirm baseline preserved**

```bash
gsettings reset org.gnome.shell.extensions.focus-on-active-window border-hide-on-grab
gsettings get org.gnome.shell.extensions.focus-on-active-window border-hide-on-grab
```

Expected: `'always-show'`. Drag a window — the border lags exactly as it did before any of these changes. (We are confirming we did not regress the default user experience.)

- [ ] **Step 2: Walk the spec's nine-item testing strategy**

Open `docs/superpowers/specs/2026-05-08-hide-border-on-grab-design.md`, find the **Testing strategy** section, and step through each numbered item:

1. Install & enable, restart shell — done already.
2. Default behavior unchanged — confirmed in Step 1 above.
3. Drag mode — covered by Task 3 Step 7.
4. Resize mode — covered by Task 3 Step 7.
5. Both — covered by Task 3 Step 7.
6. Keyboard ops — covered by Task 3 Step 9.
7. Cancelled drag — covered by Task 3 Step 8.
8. Settings change while open — covered by Task 4 Step 4.
9. Disable extension during a grab — covered by Task 3 Step 10.

If any item fails on a fresh pass, treat it as a regression in the most recent commit and `git bisect` from there.

- [ ] **Step 3: Edge case — fullscreen/maximized + grab preference**

Maximize a window. Border should be hidden by the existing maximize gate (preserved behavior). Set `border-hide-on-grab=both`. Unmaximize and try a drag/resize — the new hide path should work. Re-maximize — still hidden by the existing gate. Both gates compose correctly because both early-return inside `_syncGeometryNow`.

- [ ] **Step 4: No commit — verification only.**
