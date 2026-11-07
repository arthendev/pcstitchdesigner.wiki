A **section** is a part of the stitch pattern that the machine treats as one unit. Sections are
delimited by **section markers** — stitch points that additionally carry a marker record in the
pattern file.

Section markers are available for every design type (9 mm, MAXI and embroidery hoops).

---

## What Section Markers Do

| Behaviour | Description |
|-----------|-------------|
| **Section selection** | The [[Drawing Tools|Select Section]] tool selects every stitch of one section with a single click |
| **Machine blocks** | A pattern inserted from P-Memory or from a memory card is added as one section — the first and last stitch are marked automatically |
| **File format** | A marker is stored as control byte `0x04` in `.pcd`, `.pcq` and `.pcs` files, so it survives saving and re-opening |
| **Clipboard** | Copy/Cut keep markers, so pasted blocks stay self-contained |

Section markers look like ordinary stitch points on the canvas. In the section marker editor they are
drawn as **orange diamonds**, and a selected embroidery marker shows up as a magenta diamond when
stitch points are hidden.

> **Fallback:** If a design contains no section markers at all, the **Select Section** tool falls
> back to [[Colors|colour changes]] and treats each thread block as one section.

---

## Editing Section Markers

**Edit → Sections → Edit section markers…** opens the section marker editor.

<img width="1197" height="727" alt="sections_dialog" src="https://github.com/user-attachments/assets/2e6236d8-e707-43bf-b100-2162479fe3ec" />

The dialog works on a copy of the pattern. Nothing is written back until you press **Apply**, and
the whole edit becomes a single undo step.

| Area | Purpose |
|------|---------|
| **Section markers list** (left) | One row per existing marker, numbered by stitch number |
| **Preview** (right) | The full design; markers are orange diamonds, the current stitch is ringed in magenta |
| **Add / Remove** | Turn the selected stitch into a marker, or turn a marker back into a normal stitch |
| **`<` `>` `\|<` `>\|`** | Move the selection one stitch backwards/forwards, or jump to the first/last stitch |
| **Stitch number box** | Jump directly to a stitch number |
| **Show stitch points** | Toggles the point markers in the preview (off by default for hoop designs) |
| **Auto-center** | Keeps the selected stitch centred while navigating |
| **Ctrl + scroll** | Zooms the preview |

Select several stitches at once (drag a range in the preview, or select rows with Ctrl/Shift in the
list) to add or remove several markers in one action.

---

## Removing All Section Markers

**Edit → Sections → Remove all section markers** converts every marker back into a normal stitch in
one undoable step. Use it when a design should be treated as a single, uninterrupted block, or when
you want **Select Section** to follow the thread colours instead.

---

## Related

- [[Drawing Tools]] — the Select Section tool.
- [[Selection and Editing]] — what you can do with a selected section.
- [[Working with Stitches]] — all element types in a pattern.
