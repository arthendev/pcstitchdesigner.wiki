PC Stitch Designer provides a range of tools for interacting with the canvas. Select a tool from the **Tools** menu or from the toolbar. The active tool is shown in the status bar at the bottom-left of the window.

<img src="https://github.com/user-attachments/assets/2c08bba3-1845-457c-8535-3616f0d58dc5" />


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
| Left-click + drag on a selected point | Moves the whole selection — no need to switch to the Move tool |
| Left-click on empty canvas | Clears the selection |
| Escape | Clears the selection; with nothing selected it returns to the Pan tool |

Selected points are highlighted in blue. The selection toolbar appears for the Select Point, Select Section, Select Area, Add and Move tools — see [[Selection and Editing]] for all operations available on a selection.

> **Note:** The tools themselves have no keyboard shortcuts; they are switched from the **Tools** menu or the toolbar.

---

## Select Section Tool

**Toolbar:** Select Section icon | **Menu:** Tools → Select Section

Selects a whole section with one click, instead of dragging a range.

| Action | Result |
|--------|--------|
| Left-click near any stitch | Selects every stitch of that section |
| Hover | The section that would be selected is tinted in the canvas preview |
| Right-click + drag | Pans the canvas |
| Escape | Clears the selection |

A section is bounded by [[Sections|section markers]]: the start of the pattern, the end of the
pattern, and every marked stitch. If the design carries no section markers at all, the tool falls
back to colour changes and treats each thread block as one section.

The hit test is point-first: a click near a stitch point selects that stitch's section, and a click
near a connecting line selects the section the line is drawn in. A line broken by a colour change
belongs to neither side of the cut.

> **Tip:** For 9 mm/MAXI designs the preview uses a stronger colour and a thicker stroke, because
these designs have no thread palette to tint with.

---

## Select Area Tool

**Toolbar:** Select Area icon | **Menu:** Tools → Select Area

Selects stitches with a freehand lasso.

| Action | Result |
|--------|--------|
| Left-click + drag | Draws a freehand outline; releasing selects every stitch inside it |
| Escape / leaving the canvas | Abandons a half-drawn outline |
| Right-click + drag | Pans the canvas |

The outline is drawn as a dashed line while you drag. The resulting selection may be **sparse** — it
can contain stitches that are not next to each other. Sparse selections support copy, cut, delete,
mirror and the transform tools, but not extend/reduce/shift (which need a continuous range) and not
invert.

---

## Measure Distance Tool

**Toolbar:** Ruler icon | **Menu:** Tools → Measure Distance

Measures the distance between two stitches without modifying the pattern.

| Action | Result |
|--------|--------|
| Left-press, drag, release | Measures from the start point to the point under the cursor |
| Shift (hold while dragging) | Locks the free end to the nearest axis |
| Escape | Clears the ruler |
| Next press | Starts a new measurement |

Both ends snap to the nearest stitch point (within 10 screen pixels); otherwise the free end snaps
to the grid when *Align to Grid* is on. The readout shows the distance in millimetres plus the
horizontal and vertical offsets (Δx/Δy). The ruler stays on screen after you release, and it is
read-only — nothing is written to the pattern.

---

## Add Stitch Point Tool

**Toolbar:** Add Point icon | **Menu:** Tools → Add Stitch Point

Click anywhere on the canvas to insert a new stitch point.

| Action | Result |
|--------|--------|
| Left-click | Inserts a new stitch point |
| Backspace | Undoes the most recently added point (only while this tool is active and the last operation was an add) |
| Escape | Clears the selection; with nothing selected it returns to the Pan tool |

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
| Ctrl+Backspace | Undoes the most recent move (only while this tool is active and the last operation was a move) |
| Arrow keys | Moves the selected points by 1 unit (no auto-repeat) |
| Ctrl+→ / Ctrl+← | Shifts the whole selection one stitch toward the end / beginning |
| Ctrl+↑ / Ctrl+↓ | Extends / reduces the selection by one stitch at the end side |
| Escape | Clears the selection; with nothing selected it returns to the Pan tool |

The four **Ctrl+arrow** selection commands are handled by the Move Point tool, so they only work while it is active and something is selected. The same operations are available as buttons in the selection toolbar.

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
| Escape | Clears the selection; with nothing selected it returns to the Pan tool |

---

## Right-Click Panning (All Tools)

In any tool, pressing and holding the **right mouse button** activates temporary panning. Drag to scroll, then release to return to the current tool.

---

## Tool Summary

| Tool | Menu | Main action |
|------|------|-------------|
| Pan | Tools → Pan | Scroll the canvas |
| Select | Tools → Select Stitch Points | Select a continuous range |
| Select Section | Tools → Select Section | Select a whole section |
| Select Area | Tools → Select Area | Select stitches with a freehand lasso |
| Add | Tools → Add Stitch Point | Insert a new point |
| Move | Tools → Move Stitch Point | Reposition a point |
| Delete | Tools → Delete Stitch Point | Remove a point |
| Measure | Tools → Measure Distance | Measure a distance (read-only) |

See also [[Keyboard Shortcuts]] for key bindings associated with each tool.
