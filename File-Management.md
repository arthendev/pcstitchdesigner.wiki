## Supported File Formats

### Native formats (read and write)

| Extension | Format | Notes |
|-----------|--------|-------|
| `.pcd` | 9 mm stitch pattern | Original native format; can be sent to P-Memory |
| `.pcq` | MAXI stitch pattern | Original native format; can be sent to P-Memory |
| `.9mm` | 9 mm stitch file | Can embed a template image and sewing data |
| `.max` | MAXI stitch file | Can embed a template image and sewing data |
| `.pcs` | Embroidery pattern | Stores a 16-thread palette; can be written to a memory card |

### Import-only formats (read)

Third-party embroidery files are **opened**, not written. They are converted to PC Stitch Designer
designs and placed in the smallest hoop that holds them (see below).

| Extension | System | Notes |
|-----------|--------|-------|
| `.dst` | Tajima | No thread table — the default palette is used |
| `.jef` | Janome | Thread table becomes the palette |
| `.pec` | Brother | Colour indices resolved to thread colours |
| `.pes` | Brother | Container around a PEC block; named threads take priority |
| `.hus` | Husqvarna Viking | Compressed; fixed 29-colour thread table |
| `.vip` | Husqvarna / PFAFF | Compressed; true 24-bit thread colours and an optional note |
| `.vp3` | Husqvarna / PFAFF | One colour block per thread; the block colours become the palette |

An invalid or truncated file is reported: a broken header raises an error, while a file that ends
before its declared record count is still loaded and the missing part is reported as a warning.

---

## New Pattern

**File → New** (Ctrl+N) clears the canvas and starts a blank pattern.

If the current pattern has unsaved changes, you are asked whether to save before continuing.

> After creating a new pattern, set the design type via the **Design** menu before adding stitches. See [Design Types and Hoops](Design-Types-and-Hoops.md).

---

## Opening a Pattern

### Standard File Dialog

**File → Open** (Ctrl+O) opens the system file dialog filtered to *All Supported Files*. Select a
file and click **Open**.

When an import-only file is opened, the design is **fitted into a hoop**: the smallest hoop that
holds it is chosen, the design is centred, and a design larger than the large hoop is scaled down
evenly (you are told the percentage). The file is not modified on disk.

### Pattern Browser

**File → Browser** opens the Pattern Browser — a file dialog with a built-in live preview panel.

<img width="900" alt="pattern_browser" src="https://github.com/user-attachments/assets/b0179238-d39e-468d-875a-de855eb553bf" />

**Browser features:**

- **File type filter** — Choose between:
  - All Supported Files
  - Stitch Files (`.pcd`, `.pcq`, `.9mm`, `.max`)
  - 9mm Stitch Files (`.pcd`, `.9mm`)
  - MAXI Stitch Files (`.pcq`, `.max`)
  - Embroidery Files (`.pcs`, `.dst`, `.jef`, `.pec`, `.pes`, `.hus`, `.vip`, `.vp3`)
  - All Files
- **Preview panel** — Shows the selected pattern rendered with its thread colours, scaled to fit the panel. Colour changes break the line, as they do on the canvas. The start stitch is marked green and the end stitch red.
- **Pattern information** — Displays stitch type, element count, colour count (if any), and pattern dimensions in mm.

Click **Open** (or double-click a file) to load the selected pattern.

### From Machine Memory Card

Patterns stored on a connected machine's memory card can be loaded directly
without saving them to disk first. Use **Machine → Load Card Stitch** to browse
and open patterns from the card. See [Memory Card](Memory-Card) for details.

---

## Saving a Pattern

| Action | Shortcut | Behaviour |
|--------|----------|-----------|
| **File → Save** | Ctrl+S | Saves to the current file path. If no file is open yet, prompts for a location (same as Save As). |
| **File → Save As** | Ctrl+Shift+S | Always prompts for a new file name and location. |

The title bar asterisk (`*`) disappears after a successful save.

**Save As proposes the formats the design type can use:**

| Design type | Offered formats | Default |
|-------------|-----------------|---------|
| 9 mm | `.pcd`, `.9mm` | `.pcd` |
| MAXI | `.pcq`, `.max` | `.pcq` |
| Hoop designs | `.pcs` | `.pcs` |

`.9mm` and `.max` files additionally store the template image as an embedded preview, so it comes
back when the file is reopened. A note that is too long for the selected format is reported before
saving. An embroidery palette that is not exactly 16 colours is padded or reduced after your
confirmation.

---

## Recent Files

**File → Open Recent** lists the last 20 opened files. Each entry has an **Alt+_n_** shortcut (Alt+1 through Alt+0 for the first 10).

Select **Clear List** at the bottom of the submenu to clear the history.

---

## Exiting the Application

**File → Exit** (Alt+F4) closes the application. If there are unsaved changes, you are prompted to save.
