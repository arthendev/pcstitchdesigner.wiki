PC Stitch Designer provides a range of tools for interacting with the canvas. Select a tool from the **Tools** menu or from the toolbar. The active tool is shown in the status bar at the bottom-left of the window.

<img width="900" alt="toolbar_tools" src="https://github.com/user-attachments/assets/1441ca29-b6b3-4ef8-badf-a61bab078221" />

---

## Pan Tool

**Toolbar:** Pan icon | **Menu:** Tools → Pan

Use Pan to scroll the canvas without accidentally modifying the pattern.

| Action | Result |
|--------|--------|
| Left-click + drag | Scrolls the canvas |
| Right-click + drag | Pans (available in all tools) |
| Ctrl + scroll wheel | Zooms in/out keeping the cursor position fixed |

The cursor changes from an open hand (idle) to a closed hand (dragging).

> **Tip:** Right-click + drag pans the canvas regardless of which tool is active, so you can scroll without switching tools.

---

## Select Stitch Points Tool

**Toolbar:** Select icon | **Menu:** Tools → Select Stitch Points

Use Select to pick one or more stitch points for editing operations (cut, copy, delete, mirror, resize/rotate, etc.).

| Action | Result |
|--------|--------|
| Left-click on a point | Selects that single point |
| Left-click + drag | Selects a contiguous range from the nearest start point to the nearest end point |
| Left-click on empty canvas | Clears the selection |
| Ctrl+Up/Down Arrows | Increase/Reduce the selection by 1 stitch point |
| Ctrl+Left/Right Arrows | Move selection towards beginning / end of stitch pattern |
| Escape | Clears the selection |

Selected points are highlighted in blue. The selection toolbar appears while this tool is active, providing buttons to extend, reduce, or shift the selection by one stitch. See [[Selection and Editing]] for all operations available on a selection.

**Temporary tool switch:** While the Add Point tool is active, hold **Ctrl** to temporarily switch to Select. While the Move Point tool is active, hold **Ctrl** to temporarily switch to Select.

---

## Add Stitch Point Tool

**Toolbar:** Add Point icon | **Menu:** Tools → Add Stitch Point

Click anywhere on the canvas to insert a new stitch point.

| Action | Result |
|--------|--------|
| Left-click | Inserts a new stitch point |
| Backspace | Undoes the most recently added point (only while this tool is active and the last operation was an add) |
| Ctrl (hold) | Temporarily switches to the Select tool |
| Escape | Clears any active selection |

**Insertion position:** If points are currently selected, the new point is inserted immediately after the end of the selection. Otherwise it is appended at the end of the pattern.

**Preview overlay:** While moving the mouse, the tool draws a preview:
- A blue dashed line from the preceding point to the cursor position.
- A blue dashed line from the cursor position to the following point (if one exists).
- A small circle at the cursor showing where the point will land.

**Grid snapping:** If *Align to Grid* is enabled (Design menu), new points are snapped to the nearest integer canvas unit.

---

## Move Stitch Point Tool

**Toolbar:** Move Point icon | **Menu:** Tools → Move Stitch Point

Drag existing stitch points to new positions.

| Action | Result |
|--------|--------|
| Left-click + drag on a point | Moves that point (or all selected points if it belongs to a selection) |
| Release | Commits the move as an undoable action |
| Backspace | Undoes the most recent move (only while this tool is active and the last operation was a move) |
| Ctrl (hold) | Temporarily switches to the Select tool |
| Arrow keys | Moves selected points by 1 unit in the arrow direction |

**Batch moves:** If the clicked point is part of an active selection, all selected points move together by the same delta.

**Hit radius:** A point is "clickable" within 16 screen pixels (scales with zoom level). This means the effective click area shrinks as you zoom out.

**Live preview:** The point (or group) follows the cursor during the drag, with dashed connection lines updating in real time.

---

## Delete Stitch Point Tool

**Toolbar:** Delete Point icon | **Menu:** Tools → Delete Stitch Point

Click on a stitch point to remove it.

| Action | Result |
|--------|--------|
| Left-click near a point | Deletes the nearest point within 2 canvas units |
| Backspace | Undoes the most recent deletion (only while this tool is active and the last operation was a delete) |
| Escape | No effect |

---

## Right-Click Panning (All Tools)

In any tool, pressing and holding the **right mouse button** activates temporary panning. Drag to scroll, then release to return to the current tool.

---

## Tool Summary

| Tool | Shortcut in menu | Main action |
|------|-----------------|-------------|
| Pan | Tools → Pan | Scroll the canvas |
| Select | Tools → Select Stitch Points | Select a range |
| Add | Tools → Add Stitch Point | Insert a new point |
| Move | Tools → Move Stitch Point | Reposition a point |
| Delete | Tools → Delete Stitch Point | Remove a point |

See also [[Keyboard Shortcuts]] for key bindings associated with each tool.
