## Zooming

| Action | Shortcut | Description |
|--------|----------|-------------|
| Zoom In | Ctrl++ | Increases zoom by ×1.25 |
| Zoom Out | Ctrl+- | Decreases zoom by ×1.25 |
| Ctrl + scroll wheel | — | Zooms in or out keeping the cursor position stationary on the canvas |

---

## Fit Commands

These commands adjust the zoom level to make a specific area fill the window:

| Action | Shortcut | Description |
|--------|----------|-------------|
| **Fit Height** | Ctrl+0 | Sets zoom so the full canvas height fits in the window |
| **Fit Screen** | — | Sets zoom so the entire canvas fits both horizontally and vertically |
| **Fit Pattern** | — | Zooms to fit the bounding box of the actual stitch points (ignores empty canvas area) |

---

## Grid

**View → Show Grid** (checkable, also in toolbar) overlays a light gray grid on the canvas. The grid step follows the design type:

| Design type | Grid step |
|-------------|-----------|
| 9 mm / MAXI | One line per stitch unit (1/6 mm) — the resolution of the machine |
| Hoop designs | One line per millimetre (6 stitch units) |

The grid is especially useful when *Align to Grid* snapping is enabled, as it makes the snap positions visible.

The default grid visibility for new patterns can be configured in [[Preferences]], together with the grid colour and the canvas background colour — separately for stitch patterns and embroidery designs.

---

## Stitch Point Markers

**View → Show Stitch Points** (checkable, also in toolbar) toggles the display of filled circle markers at each normal stitch point. When disabled, only the connecting lines are shown.

**View → Show Automatic Stitch Points** (checkable, also in toolbar) toggles the × cross markers for auto-stitches. See [[Automatic Stitches]].

---

## View Orientation

**View → View Orientation** offers two sub-options:

| Mode | Description |
|------|-------------|
| **Default** | Standard canvas orientation — x increases to the right, y increases upward |
| **Sewing Direction** | Turns the view a quarter turn so it matches the direction the machine feeds the fabric: 90° clockwise for 9 mm and MAXI, 90° counter-clockwise for hoop designs |

The active orientation is indicated by a check mark in the submenu. The toolbar **Toggle Orientation** button switches between the two modes.

The setting is kept while you switch between 9 mm and MAXI or between the two hoop sizes. Switching between sewing and hoop designs resets it to **Default**, because the quarter turn points the other way.

> The view orientation is a display-only setting and does not affect stored coordinates. The template image is rotated with the view so it stays locked to the design.

---

## Animation

**View → Animate Stitching** opens the Animation Window to preview the stitching sequence step by step. See [[Animation]] for full details.

---

## Next Steps

- [[Animation]] — preview the stitching playback.
- [[Drawing Tools]] — interact with the canvas at any zoom level.
- [[Preferences]] — set default grid and stitch-point visibility.
