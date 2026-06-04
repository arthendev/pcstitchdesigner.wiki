## Supported File Formats

| Extension | Format | Read | Write | Notes |
|-----------|--------|------|-------|-------|
| `.pcd` | 9mm stitch pattern | ✓ | ✓ | Machine transfer available |
| `.pcq` | MAXI stitch pattern | ✓ | ✓ | Machine transfer available |
| `.pcs` | Embroidery pattern | ✓ | — | Preview/import only |

---

## New Pattern

**File → New** (Ctrl+N) clears the canvas and starts a blank pattern.

If the current pattern has unsaved changes, you are asked whether to save before continuing.

> After creating a new pattern, set the design type via the **Design** menu before adding stitches. See [[Design Types and Hoops]].

---

## Opening a Pattern

### Standard File Dialog

**File → Open** (Ctrl+O) opens the system file dialog filtered to *All Supported Files* (`.pcd`, `.pcq`, `.pcs`). Select a file and click **Open**.

### Pattern Browser

**File → Browser** opens the Pattern Browser — a file dialog with a built-in live preview panel.

<img width="900" alt="pattern_browser" src="https://github.com/user-attachments/assets/b0179238-d39e-468d-875a-de855eb553bf" />

**Browser features:**

- **File type filter** — Choose between:
  - All Supported Files (`.pcd`, `.pcq`, `.pcs`)
  - Stitch Files (`.pcd`, `.pcq`)
  - Embroidery Files (`.pcs`)
  - All Files
- **Preview panel** — Shows the selected pattern rendered as connecting lines, scaled to fit the panel. The start stitch is marked green and the end stitch red.
- **Pattern information** — Displays stitch type, element count, color count (if any), and pattern dimensions in mm.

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

---

## Recent Files

**File → Open Recent** lists the last 20 opened files. Each entry has an **Alt+_n_** shortcut (Alt+1 through Alt+0 for the first 10).

Select **Clear List** at the bottom of the submenu to clear the history.

---

## Exiting the Application

**File → Exit** (Alt+F4) closes the application. If there are unsaved changes, you are prompted to save.
