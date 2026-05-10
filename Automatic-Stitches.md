## What are Automatic Stitches?

Sewing machines have a physical limit on how far the needle can travel between two consecutive stitch points. If two normal stitch points are placed further apart than this limit, the machine cannot execute the jump reliably.

**Automatic stitches** (auto-stitches) are intermediate points that PC Stitch Designer inserts *automatically* to bridge long gaps. They are computed on the fly from the existing stitch points and are displayed on the canvas as **× markers**. Auto-stitches are never stored in the file — they are recalculated each time the pattern changes.

The status bar shows the total stitch count including auto-stitches: `Stitches: 38 (4 auto)`.

---

## Showing / Hiding Auto-Stitch Markers

Toggle the × markers via:

- **View → Show Automatic Stitch Points** (checkable)
- The corresponding toolbar button (stitch cross icon)

Hiding the markers does not remove auto-stitches; they are still generated for machine output.

---

## Setting the Maximum Stitch Length

**Design → Automatic Stitches → Set Maximum Length…** opens the *Auto Stitch Length* dialog.

<!-- SCREENSHOT: Auto Stitch Length dialog -->

Two constraints control when auto-stitches are inserted:

| Setting | Description |
|---------|-------------|
| **Maximum stitch length (mm)** | If the straight-line distance between two consecutive points exceeds this value, auto-stitches are inserted to divide the gap into smaller segments. Range: 0.01–9999.99 mm. |
| **Max dx constraint (6 mm)** | Limits the longitudinal fabric transport distance between stitches. When exceeded, auto-stitches are inserted to keep the machine within its physical transport range. |

Adjust the maximum length to match your machine's specifications. After clicking **OK**, auto-stitches are recalculated immediately and the stitch count in the status bar updates.

---

## Align to Grid

**Design → Automatic Stitches → Align to Grid** (checkable) snaps auto-stitch positions to the nearest integer canvas unit (1/6 mm). This can help produce cleaner output for machines that prefer regular spacing.

---

## Remove All Auto-Stitches

**Design → Automatic Stitches → Remove All** deletes all auto-stitches from the display. Note that auto-stitches are recalculated automatically when the pattern changes or when the maximum length is updated, so this operation mainly resets the display state.

---

## Convert Auto-Stitches to Normal Stitches

**Design → Automatic Stitches → Convert to Normal Stitches** promotes all current auto-stitches to regular stitch points. They become part of the stored pattern and are saved to the file.

This is useful when you want to manually fine-tune the positions of intermediate points, or when you want to ensure the pattern is fixed and will not change if the maximum length setting is altered later.

The conversion is undoable (Ctrl+Z).

---

## Next Steps

- [[Working with Stitches]] — learn about stitch element types.
- [[Machine Communication]] — send the finished pattern to your machine.
- [[Design Types and Hoops]] — choose the right canvas for your machine.
