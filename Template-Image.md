A **template image** is a background picture displayed beneath the stitch pattern on the canvas. It serves as a tracing guide — you can draw stitch points over the image to easily follow a design.

---

## Loading a Template Image

**Design → Template Image → Load Image…** opens a file dialog filtered to common image formats:

- PNG (`.png`)
- JPEG (`.jpg`, `.jpeg`)
- GIF (`.gif`)
- BMP (`.bmp`)
- TIFF (`.tif`, `.tiff`)

After selecting a file, the image appears on the canvas as a semi-transparent overlay. It is scaled
to fit inside the working area (aspect ratio kept) and centred, and it is rotated with the view when
you switch to the sewing-direction view. You can then resize and reposition it using the
Resize/Rotate tool (see below).

---

## Resizing and Rotating the Template Image

**Design → Template Image → Resize/Rotate** enters template editing mode.

<img src="https://github.com/user-attachments/assets/7bf53e5a-c7e5-4328-b298-8b03550b1e80" />

Eight handles appear around the image:

| Handle | Location | Action |
|--------|----------|--------|
| Corner handles (×4) | Corners of the image | Resize (drags one corner freely) |
| Edge handles (×4) | Centre of each edge | Resize along one axis only |
| Rotation handles (×4) | Small circles near each corner | Rotate the image around its centre |

The **template edit toolbar** appears with two buttons:

| Button | Action |
|--------|--------|
| ✓ Accept | Applies the transformation and exits template edit mode |
| ✗ Cancel | Discards all changes and restores the previous state |

> **Where the template is stored:** a `.9mm` or `.max` file embeds the image (as a preview), so it
> comes back when the file is reopened. `.pcd`, `.pcq` and `.pcs` only store the image's **file name**,
> so the image is reloaded from the pattern's folder — you are warned if it is missing. Position,
> size and rotation are not stored in any format and must be redone after reopening.

---

## Deleting the Template Image

**Design → Template Image → Delete** removes the template image from the canvas immediately.

---

## Workflow Tips

1. Load the template image and use Resize/Rotate to align it to the canvas dimensions.
2. Switch to the **Add Stitch Point** tool.
3. Click along the outlines or key points of the image to trace the design.
4. Delete the template image when tracing is complete.

---

## Next Steps

- [[Drawing Tools]] — add stitch points over the template.
- [[View and Zoom]] — zoom in for precise tracing.
- [[Selection and Editing]] — adjust points after tracing.
