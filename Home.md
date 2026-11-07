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

<img width="1202" height="732" alt="main_window_overview_2" src="https://github.com/user-attachments/assets/3c2034ea-6278-433e-9e9e-7b45cebc63d3" />

### Title Bar

Displays the application name and the currently open file. An asterisk (`*`) appears after the filename when there are unsaved changes, e.g. `pattern.pcd * — PC Stitch Designer`.

### Menu Bar

Contains all application commands organized into menus:

| Menu | Purpose |
|------|---------|
| **File** | New, open, save, browser, recent files |
| **Edit** | Undo/redo, clipboard, selection operations, mirror, resize/rotate |
| **Tools** | Switch between drawing tools |
| **View** | Zoom, fit, grid, orientation, animation |
| **Design** | Set design type, hoop, stitch options, template image |
| **Machine** | P-Memory and memory card operations, machine configuration |
| **Settings** | Preferences (language, updates, display) |
| **Help** | Online documentation, check for updates, version info |

### Main Toolbar

The main toolbar (below the menu bar) provides one-click access to the most common actions:

| Button | Action |
|--------|--------|
| Undo / Redo | Undo or redo the last change |
| **Pan** | Scroll the canvas by dragging |
| **Select Stitch Points** | Select a range of stitch points |
| **Add Stitch Point** | Click to add new stitch points |
| **Move Stitch Point** | Drag existing points to new positions |
| **Delete Stitch Point** | Click a point to remove it |
| Zoom In / Out | Change the zoom level |
| Fit Height / Screen / Pattern | Adjust zoom to fit canvas |
| Toggle Orientation | Switch between Default and Sewing Direction views |
| Show Grid | Toggle the grid overlay |
| Show Stitch Points | Toggle stitch point markers |
| Show Auto Stitch Points | Toggle auto-stitch markers |
| Animate Stitching | Open the animation window |
| Preferences | Open the preferences dialog |

Two additional context toolbars appear when needed:

- **Selection toolbar** — shown when the Select tool is active: Extend/Reduce selection by 1, Move selection forward/backward.
- **Template edit toolbar** — shown during template resize/rotate mode: Accept or Cancel the transformation.

### Color Palette Bar

A narrow toolbar along the left edge of the window. When a pattern with thread colors is loaded, it displays a swatch for each color. Colors are available only for embroidery designs.

### Canvas

The large central area showing the stitch pattern. The canvas:

- Has a **blue border** indicating the pattern area boundaries.
- Shows stitch points as filled circles and connecting lines (colored by thread palette for embroidery designs).
- Marks the **first stitch** with a green circle and the **last stitch** with a red circle (9mm/MAXI designs only).
- Optionally shows a **grid** and **auto-stitch markers** (×).
- Can display a semi-transparent **template image** as a tracing guide.

### Status Bar

The status bar at the bottom shows four pieces of information:

| Section | Example | Description |
|---------|---------|-------------|
| Left | `Tool: Add Stitch Point` | Currently active tool |
| Right | `x: 45  y: 12  (7.5 mm, 2.0 mm)` | Cursor position in canvas units and millimetres |
| Right | `W: 15.3 mm  H: 8.2 mm` | Total size of the stitch pattern |
| Right | `Stitches: 38 (4 auto)` | Total stitch count, with auto-stitch count in parentheses |

---

## Opening a Pattern

Use **File → Open** (Ctrl+O) to open a file browser, or **File → Browser** to open the Pattern Browser with a preview window. See [File Management](File-Management.md) for details.

---

## Next Steps

- Learn about [Design Types and Hoops](Design-Types-and-Hoops.md) to choose the right canvas for your machine.
- Explore [Drawing Tools](Drawing-Tools.md) to start placing stitches.
- See [Preferences](Preferences) to configure language, machine, and update settings.
- See [Keyboard Shortcuts](Keyboard-Shortcuts.md) for a quick-reference table.
