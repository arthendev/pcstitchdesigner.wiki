## Stitch Elements

A pattern is a sequence of *elements*:

| Type | Appearance on canvas | Description |
|------|---------------------|-------------|
| **Normal stitch** | Filled circle connected by a line to the next point | A user-defined physical needle penetration point |
| **Auto-stitch** | × marker (cross) | Automatically generated intermediate point to fill a gap that exceeds a defined maximum stitch length |
| **Color change** | Line break; the thread colour changes from here | Switches to another thread of the palette (hoop designs only) |
| **Section marker** | A normal stitch point that belongs to a section | Delimits a section; shown as a diamond in the section editor |

Auto-stitches are computed dynamically according to user-defined settings. They appear on the canvas when *Show Automatic Stitch Points* is enabled. See [[Automatic Stitches]] for more.

> **Colour changes and the thread palette** belong to embroidery (hoop) designs and are not used in 9 mm/MAXI patterns, which are sewn in the machine's own thread. See [[Colors|Thread Colors and Palette]].
>
> **Section markers** exist for every design type — see [[Sections]].

---

## Coordinate System

The canvas origin (0, 0) is at the **bottom-left** corner. Coordinates increase to the right (+x) and upward (+y). The unit is **1/6 mm** (≈ 0.167 mm).

The status bar shows both raw units and millimetres for the cursor position:

```
x: 45  y: 12  (7.5 mm, 2.0 mm)
```

---

## Visual Markers

On 9mm and MAXI patterns:

| Marker | Meaning |
|--------|---------|
| Green circle | First stitch (start of pattern) |
| Red circle | Last stitch (end of pattern) |
| Blue circles + lines | Selected stitch points |
| × cross | Auto-stitch point |
| Line break | Colour change (hoop designs) or trim |

Lines between stitches are drawn in black for 9 mm/MAXI patterns and in the thread colour for hoop
designs. Colours, widths and marker sizes are set in [[Preferences]].

---

## Pattern Size and Stitch Count

The status bar always shows:

- **Pattern size:** `W: ___ mm  H: ___ mm` — the bounding box of all stitch points (size of acutal design pattern).
- **Stitch count:** `Stitches: ___ (___ auto)` — total points including auto-stitches, with the auto count shown also separately.

---

## Undo and Redo

All changes to the pattern are undoable. Use:

| Action | Shortcut |
|--------|----------|
| Undo | Ctrl+Z |
| Redo | Ctrl+Y |

The undo/redo buttons in the toolbar are greyed out when no history is available.

---

## Next Steps

- [[Selection and Editing]] — learn how to select ranges and apply batch operations.
- [[Automatic Stitches]] — configure auto-stitch gap filling.
- [[Drawing Tools]] — details on each editing tool.
- [[Embroidery]] — color changes, trim elements, and thread palettes.
