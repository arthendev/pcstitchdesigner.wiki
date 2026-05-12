The Animation Window shows a step-by-step playback of how the machine will stitch the pattern. Each step advances the "needle" by one stitch.

Open it via **View → Animate Stitching** or the corresponding toolbar button.

<img width="862" height="612" alt="animation_window" src="https://github.com/user-attachments/assets/7bdd62a9-709d-41ec-94d6-eeaa76d0e753" />

---

## Animation Canvas

The animation canvas displays the pattern with stitches drawn incrementally as playback progresses:

| Visual element | Meaning |
|---------------|---------|
| Green circle | First stitch (start of pattern) |
| Orange circle | Current needle position (moves during playback) |
| Red circle | Last stitch (visible when playback reaches the end) |
| Connecting lines | Stitches already sewn (colored by thread palette if defined) |
| Line gaps | Trim points (thread cuts) |

A **size label** above the canvas shows the pattern dimensions in mm (width × height).

---

## Playback Controls

<img width="900" alt="animation_controls" src="https://github.com/user-attachments/assets/008b101d-7336-4921-8fa5-4852c00ef371" />

| Control | Action |
|---------|--------|
| **⏮ To Start** | Jumps immediately to the first stitch |
| **▶ Play / ⏸ Pause** | Starts or pauses automatic playback. If playback is at the very start or end, pressing Play restarts from the beginning. |
| **⏭ To End** | Jumps immediately to the last stitch |
| **Speed slider** | Sets the playback speed from 5 to 50 stitches per second |
| **Progress bar** | Shows current position in the sequence. Click or drag anywhere on the bar to jump to that stitch. |

---

## Playback Behaviour

- Playback advances one stitch per timer tick at the selected speed.
- When the last stitch is reached, playback stops automatically.
- The orange needle marker moves with each step.
- Trim gaps are respected — no connecting line is drawn between a trim and the next stitch.
- Thread colors from the palette are reflected in the line colors as playback advances.

---

## Performance

The animation uses an incremental rendering approach (a cached backing pixmap), so each step only draws the new stitch rather than redrawing the entire pattern. This keeps playback smooth even for large patterns.

---

## Closing the Animation Window

Close the animation window with the standard window close button. The main window and pattern are unaffected.

---

## Next Steps

- [[Machine Communication]] — transfer the pattern to the machine after previewing.
- [[View and Zoom]] — explore other view options in the main window.
- [[Automatic Stitches]] — ensure long gaps are properly filled before animating.
