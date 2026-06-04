# PC Stitch Designer — User Manual

PC Stitch Designer is a PC application for creating and editing stitch patterns and transferring them to classic sewing machines: PFAFF Creative 7570, 7550 and 1475 CD. The primary workflow covers **9mm and MAXI patterns**: drawing stitch paths on a canvas, animating the stitching sequence, and [transferring patterns directly to and from the machine's P-Memory over a serial connection](https://github.com/arthendev/pcstitchdesigner/wiki/Machine-Communication). Memory card read/write is also supported.

**Embroidery (hoop) patterns** can be opened and previewed. Full embroidery editing is planned for a future release — see [[Embroidery]].

<img width="1000" alt="main_window" src="https://github.com/user-attachments/assets/7da7d1e2-0498-4ed1-9e99-2b469eed21a3" />

---

## Feature Overview

| Area | What you can do |
|------|----------------|
| **Drawing** | Add, move, and delete stitch points with precision tools |
| **Selection** | Select ranges, extend/reduce, cut/copy/paste, mirror, resize, rotate |
| **Auto-stitches** | Automatically fill long gaps with intermediate stitches |
| **Template image** | Load a background image to trace over |
| **Animation** | Preview how the machine will stitch the pattern step by step |
| **File I/O** | Open and save 9 mm & MAXI stitch files(PCD/PCQ); preview embroidery files (PCS)|
| **Embroidery** | Open and preview embroidery files (editing and machine tranfer are planned) |
| Machine link | Send/load patterns to/from PFAFF machine P-Memory and memory card via serial port |
| Language | UI available in English and German (selectable in Preferences) |
| Updates | Automatic check for new versions on GitHub (weekly or monthly) |

---

## Navigation

1. [[Getting Started]]
2. [[File Management]]
3. [[Design Types and Hoops]]
4. [[Drawing Tools]]
5. [[Working with Stitches]]
6. [[Selection and Editing]]
7. [[Automatic Stitches]]
8. [[Template Image]]
9. [[View and Zoom]]
10. [[Animation]]
11. [[Preferences]]
12. [[Machine Communication]]
13. [Memory Card](Memory-Card)
14. [Keyboard Shortcuts](Keyboard-Shortcuts)
15. [Embroidery](Embroidery)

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

This project was created entirely in my free time. It started when I was looking for a high-quality sewing machine and, by chance, came across a PFAFF Creative series from 1990s. Being immediately impressed by the craftsmanship and engineering of this classic machines, it was sad to see the original software tools are outdated and not usable on recent computers anymore. I decided to build a modern, user-friendly alternative, that allows owners of these remarkable machines to continue using them with their own stitch designs.

If you find this project useful and would like to say "thank you" for the work already done, you are very welcome to make a small donation.

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ALB975LFDA7AE)

Thank you!

## Disclaimer

This software is a hobby project, not related to any manufacturer of consumer or industrial sewing equipment. It comes without any warranties. Always backup your important data!