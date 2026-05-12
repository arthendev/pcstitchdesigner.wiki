## Making a Selection

Use the **Select Stitch Points** tool (toolbar or Tools menu) to select one or more consecutive stitch points.

| Action | Result |
|--------|--------|
| Click on a point | Selects that single point |
| Click + drag across the canvas | Selects all points from the nearest start to the nearest end of the drag |
| Click on empty canvas | Clears the selection |
| Ctrl+A | Selects all stitch points (**Edit → Select All**) |
| Ctrl+D | Clears the selection (**Edit → Clear Selection**) |
| Escape | Clears the selection |

Selected points are highlighted in blue with dashed connecting lines.

---

## Selection Toolbar

When the Select tool is active, a small toolbar appears with four buttons:

| Button | Menu equivalent | Action |
|--------|----------------|--------|
| Reduce by 1 | Edit → Selection → Reduce by 1 stitch | Removes the last point from the selection |
| Extend by 1 | Edit → Selection → Extend by 1 stitch | Adds the next point to the end of the selection |
| Move backwards | Edit → Selection → Move backwards | Shifts the selection one position toward the beginning of the pattern |
| Move forwards | Edit → Selection → Move forwards | Shifts the selection one position toward the end of the pattern |

---

## Clipboard Operations

These operations work on the current selection:

| Action | Shortcut | Description |
|--------|----------|-------------|
| **Copy** | Ctrl+C | Copies the selected points to the internal clipboard |
| **Cut** | Ctrl+X | Copies and then deletes the selected points |
| **Paste** | Ctrl+V | Inserts the clipboard contents after the current selection end (or at the end of the pattern) |
| **Delete** | Delete | Removes the selected points from the pattern |

> The clipboard is internal to PC Stitch Designer and cannot be shared with other applications.

---

## Inverting the Selection

**Edit → Invert Selected** flips the order of the currently selected points, effectively reversing the stitching direction for that segment.

---

## Mirroring

Apply to the currently selected points:

| Action | Menu | Result |
|--------|------|--------|
| **Mirror Vertically** | Edit → Mirror Vertically | Reflects the selected points around a horizontal axis (flips y coordinates) |
| **Mirror Horizontally** | Edit → Mirror Horizontally | Reflects the selected points around a vertical axis (flips x coordinates) |

---

## Resize / Rotate Mode

**Edit → Resize/Rotate** enters a special transformation mode for the current selection.

<img width="900" alt="selection_resize_rotate" src="https://github.com/user-attachments/assets/70eff68b-eb74-4bc0-a83f-84b90966311b" />

A green dashed bounding box appears around the selected points, with eight handles:

| Handle | Location | Action |
|--------|----------|--------|
| Corner handles (×4) | Corners of the bounding box | Resize proportionally |
| Edge handles (×4) | Centre of each edge | Resize along one axis only |
| Rotation handle (×1) | Above the top-centre | Rotate the selection around its centre |

Drag any handle to transform the selection. A live preview updates in real time.

**Confirming or cancelling:**

- Click **Accept** (✓ in the template edit toolbar) to apply the transformation.
- Click **Cancel** (✗) to discard it and restore the original positions.

The transformation is applied as a single undoable operation.

---

## Full Pattern Resize / Rotate

**Design → Template Image → Resize/Rotate** applies a similar transformation but to the **template image**, not the stitch points. See [[Template Image]] for details.

---

## Undo and Redo

All editing operations (delete, cut, paste, mirror, resize/rotate) are undoable.

| Action | Shortcut |
|--------|----------|
| Undo | Ctrl+Z |
| Redo | Ctrl+Y |

---

## Next Steps

- [[Drawing Tools]] — add and move individual stitch points.
- [[Automatic Stitches]] — fill long gaps automatically.
- [[Working with Stitches]] — understand stitch element types.
