## Supported File Formats

| Extension | Format | Read | Write | Notes |
|-----------|--------|------|-------|-------|
| `.pcd` | PC Designer 9mm stitch pattern | ✓ | ✓ | Machine transfer available |
| `.pcq` | PC Designer MAXI stitch pattern | ✓ | ✓ | Machine transfer available |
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

<!-- SCREENSHOT: Pattern Browser dialog -->

**Browser features:**

- **File type filter** — Choose between:
  - All Supported Files (`.pcd`, `.pcq`, `.pcs`)
  - Stitch Files (`.pcd`, `.pcq`)
  - Embroidery Files (`.pcs`)
  - All Files
- **Preview panel** — Shows the selected pattern rendered as connecting lines, scaled to fit the panel. The start stitch is marked green and the end stitch red.
- **Pattern information** — Displays stitch type, element count, color count (if any), and pattern dimensions in mm.

Click **Open** (or double-click a file) to load the selected pattern.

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
