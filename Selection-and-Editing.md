## Making a Selection

Three tools create selections (see [[Drawing Tools]]):

| Tool | Selection it creates |
|------|----------------------|
| **Select Stitch Points** | One continuous range, or a single point |
| **Select Section** | Every stitch of one section (or one thread block) |
| **Select Area** | A freehand lasso — possibly a **sparse** set of stitches |

| Action | Result |
|--------|--------|
| Click on a point | Selects that single point |
| Click + drag across the canvas | Selects all points from the nearest start to the nearest end of the drag |
| Click on empty canvas | Clears the selection |
| Ctrl+A | Selects all stitch points (**Edit → Select All**) |
| Ctrl+D | Clears the selection (**Edit → Clear Selection**) |
| Escape | Clears the selection; with nothing selected it returns to the Pan tool |

Selected points are highlighted in blue with dashed connecting lines.

All three selection tools also **move what they select**: press on a selected stitch and drag — the
whole selection follows, without switching to the Move Stitch Point tool. A press that never travels
far enough stays a plain click, so selecting still works as described above.

> **Sparse selections.** A lasso selection may contain stitches that are not adjacent. Copy, Cut,
> Delete, Mirror, the transform tools and the range editor work with them. Operations that need one
> unbroken run — Invert, Extend/Reduce/Shift and Paste-over-range — are disabled unless the
> selection happens to cover every stitch between its first and last point.

---

## Selection Toolbar

A compact toolbar appears while a selection-capable tool is active (Select Point, Select Section,
Select Area, Add, Move):

| Button | Menu equivalent | Action |
|--------|----------------|--------|
| **\|<** | — | Move the selection to the first stitch |
| **<** | Edit → Selection → Move backwards | Shifts the selection one position toward the beginning of the pattern |
| **>** | Edit → Selection → Move forwards | Shifts the selection one position toward the end of the pattern |
| **>\|** | — | Move the selection to the last stitch |
| **−** | Edit → Selection → Reduce by 1 stitch | Removes the last point from the selection |
| **+** | Edit → Selection → Extend by 1 stitch | Adds the next point to the end of the selection |
| **first to last** | — | Shows the first and last selected stitch number; editable when the selection is continuous |

---

## Clipboard Operations

These operations work on the current selection:

| Action | Shortcut | Description |
|--------|----------|-------------|
| **Copy** | Ctrl+C | Copies the selected points (at least two) to the internal clipboard |
| **Cut** | Ctrl+X | Copies and then deletes the selected points in one undo step |
| **Paste** | Ctrl+V | Inserts the clipboard contents after the current selection end (or at the end of the pattern) |
| **Delete** | Delete | Removes the selected points from the pattern |

The clipboard is internal and also keeps section markers. Colour-change records are kept by
Copy/Cut (so an undone Cut restores the design) but are not pasted — the colour already in effect at
the insertion point continues. Paste is disabled while a sparse area selection is active.

> The clipboard is internal to PC Stitch Designer and cannot be shared with other applications.

---

## Inverting the Selection

**Edit → Transform → Invert Selected** flips the order of the currently selected points, effectively reversing the stitching direction for that segment. It applies to continuous selections only — a sparse lasso selection cannot be reversed.

## Mirroring

Apply to the currently selected points (sparse selections included):

| Action | Menu | Result |
|--------|------|--------|
| **Mirror Vertically** | Edit → Transform → Mirror Vertically | Reflects the selected points around a horizontal axis (flips y coordinates) |
| **Mirror Horizontally** | Edit → Transform → Mirror Horizontally | Reflects the selected points around a vertical axis (flips x coordinates) |

---

## Centering the Design

**Edit → Transform → Center design** moves the whole design to the centre of the current working
area in one undoable step. It is available for hoop designs with at least one stitch.

---

## Resize / Rotate Mode

**Edit → Transform → Resize/Rotate** enters a special transformation mode for the current selection.

<img src="https://github.com/user-attachments/assets/76f543bf-9a82-4fe4-8158-2225cf5d6fd5" />


A green dashed bounding box appears around the selected points, with eight handles:

| Handle | Location | Action |
|--------|----------|--------|
| Corner handles (×4) | Corners of the bounding box | Resize proportionally |
| Edge handles (×4) | Centre of each edge | Resize along one axis only |
| Rotation handle (×1) | Above the top-centre | Rotate the selection around its centre |

Drag any handle to transform the selection. A live preview updates in real time.

While the mode is active, the **Resize/Rotate toolbar** replaces the selection toolbar and shows the
same transform as numbers:

| Control | Meaning |
|---------|---------|
| **X:** | Horizontal scale in percent |
| **Y:** | Vertical scale in percent |
| **Angle:** | Rotation in degrees (wraps at 360°) |
| **✓ / ✗** | Accept or cancel |

The handles and the numbers edit the same transform — moving one updates the other.

**Confirming or cancelling:**

- Click **Accept** (✓) to apply the transformation.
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
