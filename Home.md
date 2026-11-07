# PC Stitch Designer — User Manual

PC Stitch Designer is a PC application for creating and editing stitch patterns and transferring them to classic sewing machines: Pfaff Creative 7570, 7550 and 1475 CD. The primary workflow covers **9mm and MAXI patterns**: drawing stitch paths on a canvas, animating the stitching sequence, and [transferring patterns directly to and from the machine's P-Memory over a serial connection](https://github.com/arthendev/pcstitchdesigner/wiki/Machine-Communication). Memory card read/write is also supported.

**Embroidery (hoop) patterns** can be opened from a wide range of machine formats, edited like
stitch patterns — including thread colours and colour changes — saved as `.pcs`, and written to a
memory card. P-Memory remains reserved for 9 mm and MAXI patterns.

<img src="https://github.com/user-attachments/assets/3c2034ea-6278-433e-9e9e-7b45cebc63d3" />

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

1. [[Getting Started]]
2. [[Installation]]
3. [[File Management]]
4. [[Design Types and Hoops]]
5. [[Working with Stitches]]
6. [[Drawing Tools]]
7. [[Selection and Editing]]
8. [[Automatic Stitches]]
9. [[Template Image]]
10. [[Sections]]
11. [[View and Zoom]]
12. [[Animation]]
13. [[Embroidery]]
14. [[Colors|Thread Colors and Palette]]
15. [[Memory Card]]
16. [[Preferences]]
17. [[Machine Communication]]
18. [[Keyboard Shortcuts]]

---

## Quick Start

1. Launch **PC Stitch Designer**.
2. Choose **File → New** (Ctrl+N) to start a blank pattern.
3. Select a design type from the **Design** menu (e.g. *9mm*).
4. Choose **Add Stitch Point** from the toolbar and click on the canvas to place stitches.
5. Use **File → Save** (Ctrl+S) to save your work as a `.pcd` file.
6. Use **View → Animate Stitching** to preview the result.
7. Use **Machine → Send P-Memory** to send the stitch pattern to the sewing machine.

See [[Getting Started]] for a full walkthrough of the interface.

## Donations

This project was created entirely in my free time. It started when I was looking for a high-quality sewing machine and, by chance, came across a Pfaff Creative series from 1990s. Being immediately impressed by the craftsmanship and engineering of this classic machines, it was sad to see the original software tools are outdated and not usable on recent computers anymore. I decided to build a modern, user-friendly alternative, that allows owners of these remarkable machines to continue using them with their own stitch designs.

If you find this project useful and would like to say "thank you" for the work already done, you are very welcome to make a small donation.

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ALB975LFDA7AE)

Thank you!

## Disclaimer

This software is a hobby project, not related to any manufacturer of consumer or industrial sewing equipment. It comes without any warranties. Always backup your important data!