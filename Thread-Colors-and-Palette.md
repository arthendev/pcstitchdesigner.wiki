Embroidery (hoop) designs are sewn with several threads. PC Stitch Designer stores a **thread
palette** with the design and records a **colour change** wherever the machine has to stop and the
user changes the spool.

> 9 mm and MAXI stitch patterns are sewn with a single thread and never carry a palette —
> the colour tools below are enabled for hoop designs only.

<img src="https://github.com/user-attachments/assets/04ddbe4a-0f5f-4597-90ce-548469365401" />

---

## The Color Palette Bar

A narrow vertical bar along the left edge of the window shows one square **swatch per thread**, in
palette order. It is visible whenever an embroidery design has a palette.

| Action | Result |
|--------|--------|
| Single click on a swatch | Opens a colour picker for that thread; the change applies immediately and is undoable |

The connecting lines on the canvas are drawn in the colour that is active at each point of the
sequence, so editing a swatch recolours every stitch sewn with that thread.

If an embroidery design arrives without a colour table — for example an old file format is read or a pattern read from the machine — the palette selected in [[Preferences]] is applied automatically.

---

## Editing the Color Palette

**Edit → Colors → Edit color palette…** opens the palette editor.

<img src="https://github.com/user-attachments/assets/fc4565df-f419-4572-9525-20bd0e64274e" />

| Control | Action |
|---------|--------|
| **List** | One row per thread, showing the palette number and its RGB value |
| **Add** | Appends a new thread colour and opens the colour picker |
| **Edit** (or double-click a row) | Replaces the colour of the selected thread |
| **Remove** | Deletes the selected thread; later colour changes are renumbered automatically |
| **Drag a row** | Reorders the palette — colour-change records follow their thread |
| **Apply / Cancel** | Writes the new palette in one undo step, or discards the changes |

Removing a thread is safe: colour-change records that pointed at the removed entry move to the
colour that slides into its place, so the design keeps the colours it had.

---

## Editing Color Changes

**Edit → Colors → Edit color changes…** opens the colour-change editor.

<img src="https://github.com/user-attachments/assets/191769a6-5f3e-4394-b9a2-f4e060197e33" />

A colour change has no position of its own — it belongs to the stitch that follows it. The editor
therefore works with stitch numbers.

| Control | Action |
|---------|--------|
| **List** (left) | Every colour change as `stitch number → colour N` |
| **Preview** (right) | The design drawn in thread colours; the current stitch is ringed in magenta |
| **Add** | Inserts a colour change directly before the selected stitch |
| **Remove** | Deletes the colour change that belongs to the selected stitch |
| **Edit** | Picks a different thread from the palette |
| **`<` `>` `\|<` `>\|` and the number box** | Navigate between stitches |
| **Show stitch points / Auto-center** | Preview options, as in the section editor |

Double-clicking a swatch in the colour picker changes that palette entry; such palette edits are
staged together with the marker edits and applied in the same undo step. Press **Apply** to write
everything, or **Cancel** to discard.

A colour change also cuts the thread: no connecting line is drawn between the last stitch of the old
colour and the first stitch of the new one.

---

## Default Palette

**Settings → Preferences → Display → Thread Palette** selects the 16 colours offered for new
threads and used whenever a design has no colour table of its own:

| Palette | Character |
|---------|-----------|
| **VGA palette** | Saturated, clearly distinguishable colours (default) |
| **Pastel colors** | Softer tones |

---

## Saving and Machine Transfer

- An embroidery file (`.pcs`) and the machine's memory card always store exactly **16** thread
  colours. If the design's palette has a different size, you are asked before saving whether the
  palette may be reduced or padded with default colours.
- When writing a hoop design to a memory card, each colour block also contributes a preview image,
  so the machine shows the design in colour.

---

## Related

- [[Embroidery]] — hoop designs, file formats and machine transfer.
- [[Sections]] — colour changes are the fallback boundaries for section selection.
- [[Preferences]] — default palette and embroidery display settings.
