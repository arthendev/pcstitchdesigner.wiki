> **Current status:** Embroidery support is currently limited to **opening and previewing** PCS files. Full editing support (adding/moving stitches, managing colors, sending to machine) is planned for a future release.

---

## Hoop Design Types

Hoop designs represent patterns intended for an embroidery hoop rather than the standard 9mm/MAXI sewing foot. Two hoop sizes are available under the **Design** menu:

### Small Hoop

| Property | Value |
|----------|-------|
| Canvas width | 480 units (80.0 mm) |
| Canvas height | 480 units (80.0 mm) |

### Large Hoop

| Property | Value |
|----------|-------|
| Canvas width | 720 units (120.0 mm) |
| Canvas height | 689 units (114.8 mm) |

When a hoop-format file is opened, the canvas displays the pattern in embroidery style, including color threads.

---

## Opening and Previewing Embroidery Files

Supported formats for preview:

| Extension | Description |
|-----------|-------------|
| `.pcs` | PFAFF oldest embroidery pattern (read-only) |

Use **File → Open** (Ctrl+O) or **File → Browser** to open a file. The Pattern Browser shows a preview of the stitch path, stitch type, element count, color count, and dimensions before you open it.

See [[File Management]] for details on the file browser and supported formats.

---

## Stitch Elements in Embroidery Patterns

Embroidery patterns can contain four element types:

| Type | Description |
|------|-------------|
| **Normal stitch** | A physical needle penetration point |
| **Color change** | Marks a switch from one thread color to the next |
| **Trim** | Signals the machine to cut the thread; the stitch path has a gap after this point |
| **Auto-stitch** | Automatically generated intermediate point to limit the maximum stitch length |

These elements are read from the file and displayed on the canvas. Editing them is not yet supported.

---

## Thread Colors and the Color Palette

Embroidery patterns can carry a list of thread colors (RGB values). Each entry in the list corresponds to one spool of thread.

**Color Palette Bar:** When a pattern with color data is loaded, a narrow bar along the left edge of the window displays one color swatch per thread.

<!-- SCREENSHOT: Color palette bar with colored swatches -->

The connecting lines on the canvas are drawn in the color active at each point in the sequence. A **color change** element marks the boundary between two thread colors.

> Editing color assignments and adding color change elements are planned features for a future release.

---

## Trim Elements

A **trim** element marks a position where the machine cuts the thread. On the canvas, the connecting line between a trim and the next stitch is not drawn, resulting in a visible gap in the stitch path.

---

## Animation

The [[Animation]] window works with hoop/embroidery patterns as well as 9mm/MAXI patterns. It shows the stitch path incrementally, respecting trim gaps and thread colors from the palette.

---

## Future Plans

The following embroidery editing features are planned:

- Adding, moving, and deleting stitch points in embroidery designs
- Editing the thread color palette
- Sending embroidery designs to the machine

For current full editing and machine transfer functionality, use **9mm** or **MAXI** design types. See [[Design Types and Hoops]] and [[Machine Communication]].
