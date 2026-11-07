PC Stitch Designer supports multiple design types, each representing a different stitch technology or hoop size. The design type determines the canvas dimensions, machine encoding, and which features are available.

---

## Choosing a Design Type

Set the design type via the **Design** menu before adding stitches. The menu also shows the active type with a check mark.

---

## Design Modes

### P-Design

The active mode. It covers the 9 mm and MAXI stitch types as well as both embroidery hoop sizes.
All drawing tools, selection and transformation, sections, auto-stitches, template images, colour
editing and machine communication are available here.

### M-Design

A planned mode for defining sequences of 9 mm stitches. It is not present in the Design menu yet.

---

## Stitch Types

### 9mm

| Property | Value |
|----------|-------|
| Canvas width | 198 units (33.0 mm) |
| Canvas height | 54 units (9.0 mm) |
| Typical use | Utility and decorative stitches |

The classic 9mm stitch type for patterns that run along a narrow strip — the traditional width of a sewing machine presser foot.

### MAXI

| Property | Value |
|----------|-------|
| Canvas width | 999 units (166.5 mm) |
| Canvas height | 360 units (60.0 mm) |
| Typical use | Wide decorative patterns |

MAXI patterns span a much larger area. The machine encodes transverse fabric transport as part of each stitch record, with intermediate stitches automatically inserted where large transverse jumps are needed.

### Hoop Designs (Small Hoop, Large Hoop)

Two hoop canvas sizes are also available in the Design menu for embroidery patterns. Hoop designs
are fully editable: they can be drawn and transformed like stitch patterns, given thread colours
and colour changes, saved as `.pcs` and written to a memory card. P-Memory is not available for
them.

See [[Embroidery]] for details on hoop design types and supported file formats, and
[[Colors|Thread Colors and Palette]] for the colour tools.

---

## Coordinate Units

All positions on the canvas are stored in units of **1/6 mm** (approximately 0.167 mm). This directly matches the internal processing capabilities of PFAFF Creative 7570, 7550 and 1475 CD sewing machines. When the status bar displays cursor coordinates, it shows both raw units and the equivalent millimetre values.

For example, a point at canvas position (45, 12) is located at 7.5 mm × 2.0 mm from the canvas origin.

The canvas origin is at the **bottom-left** corner; x increases to the right and y increases upward.

---

## Normal Stitches — Align to Grid

**Design → Normal Stitches → Align to Grid** (checkable) enables snapping for manually placed and moved stitch points. When active, point positions are rounded to the nearest integer canvas unit (1/6 mm). This keeps stitches on a regular grid and ensures you see exactly the pattern as it will be stored in the sewing machine. If "Align to Grid" is disabled, the stitch points can be placed between grid lines, resulting in "cleaner" optical appearance on the computer screen but pattern transferred to the sewing machine will have coordinates aligned with the grid lines.

---

## Next Steps

- See [[Drawing Tools]] to start placing stitches on the canvas.
- See [[Automatic Stitches]] for how to handle long gaps between stitches.
- See [[Machine Communication]] for transferring patterns to the machine.
- See [[Embroidery]] for hoop design types and embroidery-specific features.
