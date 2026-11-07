> **Current status:** hoop designs can be **opened, edited, saved** and **written to a memory card**.
> They cannot be read from or written to P-Memory — that memory belongs to 9 mm and MAXI stitch
> patterns.

<img src="https://github.com/user-attachments/assets/07122ba3-1abf-4f51-bc3d-9bb7a9417dc5" />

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
| Canvas height | 690 units (115.0 mm) |

When a hoop-format file is opened, the canvas displays the pattern in embroidery style, including
thread colours. The Design menu names the active hoop so the working area is always clear; a design
too large for the large hoop is scaled down on import.

---

## Opening Embroidery Files

| Extension | Description | Import | Save |
|-----------|-------------|--------|------|
| `.pcs` | PFAFF embroidery pattern | ✓ | ✓ |
| `.dst` | Tajima | ✓ | — |
| `.jef` | Janome | ✓ | — |
| `.pec` | Brother | ✓ | — |
| `.pes` | Brother | ✓ | — |
| `.hus` | Husqvarna Viking | ✓ | — |
| `.vip` | Husqvarna / PFAFF | ✓ | — |
| `.vp3` | Husqvarna / PFAFF | ✓ | — |
| `.9mm`, `.max` | VCSM stitch files | ✓ | ✓ |

Use **File → Open** (Ctrl+O) or **File → Browser** (Ctrl+Shift+O) to open a file. The Pattern
Browser shows a preview of the stitch path in its thread colours, together with stitch type,
element count, colour count and dimensions before you open it.

### Placement in the hoop

Third-party embroidery formats store stitches around the design's own origin. On opening, PC Stitch
Designer places the design into the smallest hoop that holds it and centres it. A design larger than
the large hoop is scaled down evenly to fit and a message reports the percentage used.

See [[File Management]] for details on the file browser and formats.

---

## Stitch Elements in Embroidery Patterns

Embroidery patterns can contain four element types:

| Type | Description |
|------|-------------|
| **Normal stitch** | A physical needle penetration point |
| **Color change** | Marks a switch from one thread color to the next |
| **Section marker** | Delimits a section; shown as an orange diamond in the section editor |
| **Auto-stitch** | Automatically generated intermediate point to limit the maximum stitch length |

All drawing tools work with hoop designs: the standard drawing, selection and transformation tools
from the 9 mm / MAXI workflow are available, plus the colour and section editors. Auto-stitches are
never generated for hoop designs — the imported stitch sequence is sewn as stored.

See [[Drawing Tools]], [[Selection and Editing]] and
[[Sections]].

---

## Thread Colors and the Color Palette

Embroidery patterns can carry a list of thread colors (RGB values). Each entry in the list corresponds to one spool of thread.

**Color Palette Bar:** When a pattern with color data is loaded, a narrow bar along the left edge of the window displays one color swatch per thread. Clicking a swatch edits that thread colour.

The connecting lines on the canvas are drawn in the color active at each point in the sequence. A **color change** element marks the boundary between two thread colors.

Both the palette and the colour changes can be edited — see [[Colors|Thread Colors and Palette]].

---

## Trim Elements

A **trim** element marks a position where the machine cuts the thread. On the canvas, the connecting line between a trim and the next stitch is not drawn, resulting in a visible gap in the stitch path.

---

## Animation

The [[Animation]] window works with hoop/embroidery patterns as well as 9mm/MAXI patterns. It shows the stitch path incrementally, respecting trim gaps and thread colors from the palette.

---

## Saving and Transferring

- **File → Save / Save As** writes the design as `.pcs`. The format always stores 16 thread colours;
  if the palette has a different size you are asked before it is padded or reduced.
- **Machine → Send Card Stitch** writes the design to the machine's memory card. A hoop design
  larger than one card segment (about 32 kB) can be split into several parts, each stored as a
  separate pattern that the machine sews in turn. See [[Memory Card]].
- P-Memory and the `Machine → … P-Memory` commands apply to 9 mm and MAXI patterns only.

---

## Related

- [[Colors|Thread Colors and Palette]] — palette bar, palette editor and colour changes.
- [[Design Types and Hoops]] — hoop sizes and design types.
- [[Selection and Editing]] — editing the stitch points of a design.
- [[Memory Card]] — transferring designs to and from the card.
