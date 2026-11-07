## System Requirements

- Windows, Linux or MacOS operating system
- Python 3.12 with PyQt5 (when running from source), or the standalone `PCStitchDesigner.exe` build for Windows
- Compatible sewing machine connected via serial (COM) port for machine communication (e.g. USB cable)

---

## Launching the Application

**From the executable:** Double-click `PCStitchDesigner.exe`.

**From source:**
```
python pc_designer.py
```

To run from sources, you'd need Python with required libraries. Check [Installation](Installation.md) for details.

---

## Window Layout

The main window is divided into the following areas:

<img width="1202" height="732" src="https://github.com/user-attachments/assets/3c2034ea-6278-433e-9e9e-7b45cebc63d3" />

### Title Bar

Displays the application name and the currently open file. An asterisk (`*`) appears after the filename when there are unsaved changes, e.g. `pattern.pcd * — PC Stitch Designer`.

### Menu Bar

Contains all application commands organized into menus:

| Menu | Purpose |
|------|---------|
| **File** | New, open, browser, save, recent files |
| **Edit** | Undo/redo, clipboard, **Transform** (mirror, resize/rotate, centre), **Selection**, **Sections**, **Colors** |
| **Tools** | Switch between Pan, the three selection tools, Add, Move, Delete and Measure Distance |
| **View** | Orientation, zoom, fit, grid and point visibility, animation |
| **Design** | Design type and hoop, stitch options, template image, Design Info |
| **Machine** | P-Memory and memory card operations |
| **Settings** | Preferences (language, machine, display, palette, updates) |
| **Help** | Online documentation, check for updates, donate, about |

### Main Toolbar

The main toolbar (below the menu bar) provides one-click access to the most common actions:

| Button | Action |
|--------|--------|
| Undo / Redo | Undo or redo the last change |
| **Pan** | Scroll the canvas by dragging |
| **Select Stitch Points** | Select a range of stitch points |
| **Select Section** | Select a whole section with one click |
| **Select Area** | Select stitches with a freehand lasso |
| **Add Stitch Point** | Click to add new stitch points |
| **Move Stitch Point** | Drag existing points to new positions |
| **Delete Stitch Point** | Click a point to remove it |
| **Measure Distance** | Measure between two points (read-only) |
| Zoom In / Out | Change the zoom level |
| Fit Height / Screen / Pattern | Adjust zoom to fit canvas |
| Toggle Orientation | Switch between Default and Sewing Direction views |
| Show Grid | Toggle the grid overlay |
| Show Stitch Points | Toggle stitch point markers |
| Show Auto Stitch Points | Toggle auto-stitch markers |
| Animate Stitching | Open the animation window |
| Preferences | Open the preferences dialog |
| Design Info | Show a summary of the current design |

Three additional context toolbars appear when needed:

- **Selection toolbar** — shown while one of the selection-capable tools is active (Select Point, Select Section, Select Area, Add, Move): Extend/Reduce by 1, jump to first/last, move forward/backward, and `first to last` stitch-number boxes that show — and for continuous selections also edit — the selected range.
- **Resize/Rotate toolbar** — shown while a selection is being transformed: X/Y scale in percent, rotation angle in degrees, and Accept/Cancel.
- **Template edit toolbar** — shown during template resize/rotate mode: Accept or Cancel the transformation.

### Color Palette Bar

A narrow toolbar along the left edge of the window. For embroidery designs it displays a swatch for each thread colour; **clicking a swatch opens a colour picker** for that thread. 9 mm and MAXI patterns are sewn in the machine's own thread and have no palette. See [Thread Colors and Palette](Colors.md).

### Canvas

The large central area showing the stitch pattern. The canvas:

- Has a **blue border** indicating the pattern area boundaries.
- Shows stitch points as filled circles and connecting lines (colored by thread palette for embroidery designs).
- Marks the **first stitch** with a green circle and the **last stitch** with a red circle (9mm/MAXI designs only).
- Optionally shows a **grid** and **auto-stitch markers** (×).
- Can display a semi-transparent **template image** as a tracing guide.

### Status Bar

The status bar at the bottom shows:

| Section | Example | Description |
|---------|---------|-------------|
| Left | `Tool: Add Stitch Point` | Currently active tool |
| Right | `x: 45  y: 12  (7.50 mm, 2.00 mm)` | Cursor position in canvas units and millimetres (hoop designs show millimetres only) |
| Right | `Size: 15.3 × 8.2 mm` | Size of the stitch pattern (bounding box) |
| Right | `Colors: 5` | Thread colours used — shown for embroidery designs only |
| Right | `Stitches: 38 (4 auto)` | Total stitch count, with the auto-stitch count in parentheses |
| Right | `Type: 9mm` | Active design type (`9mm`, `MAXI`, `Hoop 80×80`, `Hoop 120×115`) |

---

## Opening a Pattern

Use **File → Open** (Ctrl+O) to open a file browser, or **File → Browser** to open the Pattern Browser with a preview window. See [File Management](File-Management.md) for details.

---

## Next Steps

- Learn about [Design Types and Hoops](Design-Types-and-Hoops.md) to choose the right canvas for your machine.
- Explore [Drawing Tools](Drawing-Tools.md) to start placing stitches.
- See [Preferences](Preferences) to configure language, machine, and update settings.
- See [Keyboard Shortcuts](Keyboard-Shortcuts.md) for a quick-reference table.
