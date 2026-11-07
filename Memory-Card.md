PC Stitch Designer can browse, load, save, and delete patterns stored on a
sewing machine's external memory card. This works with the same serial
connection used for P-Memory operations.

---

## Supported Cards

<img src="https://github.com/user-attachments/assets/84becb6b-288a-4786-83e3-8d8767a2f652" />

Only the special **Creative Card** (pictured above) can be used to store your
own stitch patterns. It is a writable memory card designed specifically for
saving user-created designs.

> **Important:** Standard embroidery cards that come pre-loaded with embroidery
> designs are **read-only**. They cannot be used to write user patterns, and
> the copyrighted contents cannot be transferred to the PC.

---

## Supported Machines

| Machine model | Card slot | 9 mm / MAXI patterns | Embroidery designs |
|---------------|-----------|----------------------|--------------------|
| PFAFF Creative 7570 | ✓ | ✓ | ✓ |
| PFAFF Creative 7560 | ✓ | — | ✓ |
| PFAFF Creative 7562 | ✓ | — | ✓ |
| PFAFF Creative 7550 | — | — | — |
| PFAFF Creative 1475 CD | — | — | — |

The feature requires an active serial connection configured in [[Preferences]]. The
card commands in the **Machine** menu are enabled according to the configured model, so an
unavailable write is never offered.

---

## Opening the Memory Card Dialog

Access card operations via the **Machine** menu:

| Menu item | Action |
|-----------|--------|
| **Machine → Load Card Stitch** | Browse and load a pattern from the memory card |
| **Machine → Send Card Stitch** | Write the current pattern to the memory card |
| **Machine → Insert Card Stitch** | Insert a pattern from the card into the current design |
| **Machine → Delete Card Stitch** | Delete a pattern from the memory card |

Loading, inserting and deleting commands open the Memory Card dialog, pre-selecting the relevant action.

---

## Memory Card Dialog Layout

<img src="https://github.com/user-attachments/assets/cc8a2816-31a9-4c64-8df5-2d52820d7ac5" />

The dialog shows all patterns stored on the card, organized into three tabs:

| Tab | Content |
|-----|---------|
| **9mm** | 9 mm stitch patterns |
| **MAXI** | MAXI stitch patterns |
| **Embroidery** | Embroidery (hoop) patterns |

At the top, a summary header displays:

- **Card number** — the card's identifier
- **Pattern counts** — number of 9mm, MAXI, and Embroidery patterns on the card

Each tab shows an icon grid with small thumbnail previews of the patterns.
Thumbnails are decoded from preview data stored on the card.

An info panel on the right shows:
- Name of the currently selected pattern
- Size in bytes
- Action button (Load / Insert / Delete, depending on the operation)

> **Tip:** Double-click a pattern to trigger the action immediately.

---

## Operations

### Load a Pattern from Card

1. Open **Machine → Load Card Stitch**.
2. Select the desired pattern tab (9mm, MAXI, or Embroidery).
3. Click a pattern thumbnail.
4. Click **Load**.

The pattern replaces the current canvas contents. If there are unsaved changes,
save first.

### Send (Write) Pattern to Card

1. Open **Machine → Send Card Stitch**.
2. If the document has a saved file name, that name is used automatically. If
   the pattern was loaded from a memory card, the card's original name is used.
3. When the **Always ask for filename** setting is enabled in
   [[Preferences]] → Extended, or when the document is unnamed, a
   filename prompt dialog is shown. It is pre-filled with the current document
   name if one exists, giving a preview of how the name will appear on the
   machine. Accents are folded and characters the machine cannot store are
   dropped.
4. The current pattern is written to the card.
5. The dialog verifies the write by re-querying the card index.

**Oversized embroidery designs.** A card segment holds about 32 kB. A hoop design that is larger
is offered for **splitting**: you are asked to confirm, and the design is then stored as several
patterns (`NAME`, `NAME-2`, …), each in its own slot, which the machine sews in turn. The split
points follow colour changes and stitch sections wherever possible, so no colour block is cut
unnecessarily. If the write is cancelled, any parts already written stay on the card.

### Insert Pattern from Card

Similar to Load, but the pattern from the card is *inserted* into the current
pattern rather than replacing it.

1. Open **Machine → Insert Card Stitch**.
2. Select the pattern to insert.
3. Click **Insert**.

### Delete a Pattern from Card

1. Open **Machine → Delete Card Stitch**.
2. Select the pattern to delete.
3. Click **Delete**.
4. Confirm the deletion in the prompt dialog.
5. The card index is re-queried to update the pattern list.

---

## Card Communication

The dialog communicates with the machine via the serial port configured in
[[Preferences]]. A progress bar shows the status during data
transfer.

---

## Next Steps

- [[Machine Communication]] — P-Memory operations and serial setup.
- [[Preferences]] — configure machine model and COM port.
- [[File Management]] — save and open patterns from disk.
