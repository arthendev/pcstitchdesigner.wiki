## What are Automatic Stitches?

Sewing machines have a physical limit on how far apart two consecutive stitch points can be. If two normal stitch points are placed further apart than this limit, the machine would not be able to execute the jump reliably.

**Automatic stitches** (auto-stitches) are intermediate points that PC Stitch Designer inserts *automatically* to bridge long gaps. They are computed on the fly from the existing stitch points and are displayed on the canvas as **× markers**. Auto-stitches are both send in final pattern to the machine as well as stored in a stitch file.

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
| **Maximum stitch length (mm)** | If the straight-line distance between two consecutive points exceeds this value, auto-stitches are inserted to divide the gap into smaller segments. |
| **Max dx constraint (6 mm)** | Limits the longitudinal fabric transport distance between stitches. When exceeded, auto-stitches are inserted to keep the machine within its physical transport range. |

After clicking **OK**, auto-stitches are recalculated immediately and the stitch count in the status bar updates.

---

## Align to Grid

**Design → Automatic Stitches → Align to Grid** (checkable) snaps auto-stitch positions to the nearest integer canvas unit (1/6 mm). This matches exactly the spacing which machine can process internally. Use it to see the exact pattern which machine will get from PC and will be processing.

---

## Remove All Auto-Stitches

**Design → Automatic Stitches → Remove All** deletes all auto-stitches. Note that insertion of auto-stitches will be then completely disabled and the pattern transferred to the machine will also not include any auto-stitches.

---

## Convert Auto-Stitches to Normal Stitches

**Design → Automatic Stitches → Convert to Normal Stitches** promotes all current auto-stitches to regular stitch points. They become part of the stored pattern and can be manually edited by the user.

This is useful when you want to manually fine-tune the positions of intermediate points. Often you will get better sewing result by doing manual fine-tuning than relying on automatic rounding of the stitch points' coordinates to the resolution of the machine.

The conversion is undoable (Ctrl+Z in not available).

---

## Next Steps

- [[Working with Stitches]] — learn about stitch element types.
- [[Machine Communication]] — send the finished pattern to your machine.
- [[Design Types and Hoops]] — choose the right canvas for your machine.
