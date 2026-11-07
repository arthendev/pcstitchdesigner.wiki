PC Stitch Designer can connect directly to classic PFAFF sewing machines via a serial (COM) port to read and write patterns stored in the machine's internal **P-Memory**.

---

## Supported Machines

| Machine model | P-Memory | Memory card | High-speed |
|---------------|----------|-------------|------------|
| PFAFF Creative 7570 | ✓ | ✓ (9 mm, MAXI, embroidery) | ✓ |
| PFAFF Creative 7560 | — | ✓ (embroidery only) | ✓ |
| PFAFF Creative 7562 | — | ✓ (embroidery only) | ✓ |
| PFAFF Creative 7550 | ✓ | — | ✓ |
| PFAFF Creative 1475 CD | ✓ | — | — |

The application knows what each model can do, so the **Machine** menu only enables the commands that
apply:

- The 7560 and 7562 have no P-Memory, so the P-Memory commands remain disabled for them.
- Hoop (embroidery) designs cannot be stored in P-Memory. **Send P-Memory** and **Insert P-Memory**
  are disabled while a hoop design is open — use the memory card instead.
- The 1475 CD has no high-speed mode.

---

## Interface cable

In order to connect your sewing machine to the PC, a dedicated interface cable is needed. Either the original serial cable or a modern USB cable can be used.

<img width="500" alt="interface_cable_usb_800px" src="https://github.com/user-attachments/assets/9bf4e356-f66e-4b88-a583-df85a3a0f7e8" />

If you need one, send me an e-mail and we'll see what can be done:
<br>
<img width="161" height="17" alt="mail" src="https://github.com/user-attachments/assets/7d81cc98-e343-4d55-b6ad-a06b17502218" />


---

## Serial Connection Setup

1. Connect the machine to the PC with the appropriate serial cable.
2. Open **Settings → Preferences** and go to the **Machine** section.
3. Select your **machine model** from the dropdown.
4. Select the **COM port** the cable is connected to. Use **Refresh** if the port does not appear.
5. Optionally enable **High-speed mode** (not available for 1475 CD).
6. Click **Test Connection** to confirm the machine answers on that port.
7. Click **OK**.

See [[Preferences]] for full configuration details.

---

## P-Memory Dialog

The **P-Memory** dialog manages the pattern slots in the machine's internal memory.

Open it via the **Machine** menu:

| Menu item | Action |
|-----------|--------|
| **Machine → Load P-Memory** | Opens dialog to read a pattern from the machine |
| **Machine → Send P-Memory** | Opens dialog to write the current pattern to the machine |
| **Machine → Insert P-Memory** | Opens dialog to insert a pattern from the machine into the current design |
| **Machine → Delete P-Memory** | Opens dialog to delete a slot from the machine |

All four open the same P-Memory dialog, pre-selecting the relevant action.

<img width="322" alt="pmemory_dialog" src="https://github.com/user-attachments/assets/2a96a0c3-48ad-40fa-b1c5-95e4d6f4a076" />


### P-Memory Dialog Layout

| Element | Description |
|---------|-------------|
| **Slot table** | Lists each P-Memory slot with its number (P0, P1, …), type (9mm/MAXI), and size (stitch count) |
| **Free memory** | Shows how many bytes remain available in P-Memory |
| **Progress bar** | Displays transfer progress during send/load operations |
| **Action buttons** | Context-dependent; see below |

---

## P-Memory Operations

### Send (Write) Pattern to Machine

Transfers the current pattern from PC to a selected P-Memory slot.

1. Open **Machine → Send P-Memory**.
2. Select the target slot in the table.
3. Click **Write**.

Before sending, the dialog checks that enough free memory is available. If the slot already contains data, you are asked to confirm deletion of the existing content. A progress bar shows transfer progress.

### Load Pattern from Machine

Reads a pattern from a P-Memory slot into the PC.

1. Open **Machine → Load P-Memory**.
2. Select the slot to load.
3. Click **Load**.

The pattern replaces the current canvas contents. If there are unsaved changes, save first.

### Insert Pattern from Machine

Similar to Load, but the pattern from the machine is *inserted* into the current pattern rather than replacing it.

1. Open **Machine → Insert P-Memory**.
2. Select the slot.
3. Click **Insert**.

### Delete a P-Memory Slot

Removes a pattern from the machine's P-Memory.

1. Open **Machine → Delete P-Memory**.
2. Select the slot.
3. Click **Delete**. A confirmation dialog appears before deletion.

### Preview a Slot

Select a slot and click **Preview** to display a temporary preview window showing the pattern's stitch path and dimensions, without loading it into the editor.

<img width="794" alt="pmemory_dialog_preview" src="https://github.com/user-attachments/assets/abe866cd-5eb5-4f22-9fc4-bd8c64c691d6" />

---

## Memory Card

In addition to the internal P-Memory, PC Stitch Designer can also browse,
load, save, and delete patterns on the machine's external memory card.
Card operations use the same serial connection configured in Preferences.

See [[Memory Card]] for full details on card operations, the card dialog layout,
and supported actions.

---

## Memory Calculation

Before sending, PC Stitch Designer calculates how many bytes the pattern will require in P-Memory, accounting for:

- Auto-stitches that will be inserted to satisfy the maximum stitch length.
- MAXI intermediate stitches required for large transverse jumps.

If the required bytes exceed the available free memory, a warning is shown and the transfer is blocked.

---

## Troubleshooting

| Problem | Solution |
|---------|---------|
| COM port not listed | Connect the cable, then click **Refresh** in Preferences |
| Transfer fails immediately | Verify machine model and COM port in Preferences; check cable |
| Transfer errors | Try disabling high-speed mode in Preferences |
| Machine not responding | Ensure the machine is powered on, connected and correct serial port is selected in Preferences |

---

## Next Steps

- [[Preferences]] — configure machine model and COM port.
- [[Memory Card]] — work with patterns stored on a memory card.
- [[Automatic Stitches]] — ensure the pattern satisfies stitch length limits before sending.
- [[Animation]] — preview the pattern before transferring.
