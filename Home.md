# PC Stitch Designer — User Manual

PC Stitch Designer is a PC application for creating and editing stitch patterns and transferring them to classic sewing machines: Pfaff Creative 7570, 7550 and 1475 CD. The primary workflow covers **9mm and MAXI patterns**: drawing stitch paths on a canvas, animating the stitching sequence, and [transferring patterns directly to and from the machine's P-Memory over a serial connection](https://github.com/arthendev/pcstitchdesigner/wiki/Machine-Communication). Memory card read/write is also supported.

**Embroidery (hoop) patterns** can be opened from a wide range of machine formats, edited like
stitch patterns — including thread colours and colour changes — saved as `.pcs`, and written to a
memory card. P-Memory remains reserved for 9 mm and MAXI patterns.

<img width="1202" height="732" alt="main_window_overview_2" src="https://github.com/user-attachments/assets/3c2034ea-6278-433e-9e9e-7b45cebc63d3" />

---

## Feature Overview

| Area | What you can do |
|------|----------------|
| **Drawing** | Add, move, and delete stitch points with precision tools |
| **Measuring** | Measure the distance between two stitches with the ruler tool |
| **Selection** | Range, section and freehand area selection; extend/reduce/shift; cut/copy/paste; mirror, resize, rotate, centre |
| **Sections** | Mark sections in a design and select a whole section with one click |
| **Thread colors** | Edit the embroidery thread palette and the colour changes between threads |
| **Auto-stitches** | Automatically fill long gaps with intermediate stitches |
| **Template image** | Load a background image to trace over |
| **Animation** | Preview how the machine will stitch the pattern step by step |
| **File I/O** | Open and save `PCD`/`PCQ`/`9mm`/`MAX`/`PCS`; import `DST`, `JEF`, `PEC`, `PES`, `HUS`, `VIP` and `VP3` |
| **Embroidery** | Open, edit and save hoop designs, including colours; write them to a memory card |
| **Machine link** | Send/load patterns to/from the machine's P-Memory and memory card over a serial connection |
| **Languages** | UI available in twelve languages (selectable in Preferences) |
| **Updates** | Automatic check for new versions on GitHub (weekly or monthly) |

---

## Navigation

1. [Getting Started](Getting-Started.md)
2. [Installation](Installation.md)
3. [File Management](File-Management.md)
4. [Design Types and Hoops](Design-Types-and-Hoops.md)
5. [Drawing Tools](Drawing-Tools.md)
6. [Working with Stitches](Working-with-Stitches.md)
7. [Selection and Editing](Selection-and-Editing.md)
8. [Sections](Sections.md)
9. [Thread Colors and Palette](Colors.md)
10. [Automatic Stitches](Automatic-Stitches.md)
11. [Template Image](Template-Image.md)
12. [View and Zoom](View-and-Zoom.md)
13. [Animation](Animation.md)
14. [Preferences](Preferences.md)
15. [Machine Communication](Machine-Communication.md)
16. [Memory Card](Memory-Card.md)
17. [Keyboard Shortcuts](Keyboard-Shortcuts.md)
18. [Embroidery](Embroidery.md)

---

## Quick Start

1. Launch **PC Stitch Designer**.
2. Choose **File → New** (Ctrl+N) to start a blank pattern.
3. Select a design type from the **Design** menu (e.g. *9mm*).
4. Choose **Add Stitch Point** from the toolbar and click on the canvas to place stitches.
5. Use **File → Save** (Ctrl+S) to save your work as a `.pcd` file.
6. Use **View → Animate Stitching** to preview the result.
7. Use **Machine → Send P-Memory** to send the stitch pattern to the sewing machine.

See [Getting Started](Getting-Started.md) for a full walkthrough of the interface.

## Donations

This project was created entirely in my free time. It started when I was looking for a high-quality sewing machine and, by chance, came across a Pfaff Creative series from 1990s. Being immediately impressed by the craftsmanship and engineering of this classic machines, it was sad to see the original software tools are outdated and not usable on recent computers anymore. I decided to build a modern, user-friendly alternative, that allows owners of these remarkable machines to continue using them with their own stitch designs.

If you find this project useful and would like to say "thank you" for the work already done, you are very welcome to make a small donation.

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ALB975LFDA7AE)

Thank you!

## Disclaimer

This software is a hobby project, not related to any manufacturer of consumer or industrial sewing equipment. It comes without any warranties. Always backup your important data!