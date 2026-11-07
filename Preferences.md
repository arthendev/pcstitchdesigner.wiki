Open the Preferences dialog via **Settings → Preferences** or the gear icon in the toolbar.

The dialog is divided into three sections: **General**, **Display**, and **Extended**.

---

## General Preferences

<img src="https://github.com/user-attachments/assets/1b234786-c7fa-4954-a084-13fbe81c645d" />


| Setting | Options | Description |
|---------|---------|-------------|
| **Language** | System Default, English, Čeština, Dansk, Deutsch, Español, Français, Italiano, Nederlands, Polski, Русский, Slovenčina, Svenska | Sets the UI language. A restart is required for the change to take effect. |
| **Check for Updates** | Weekly / Monthly / Never | How often the application automatically checks GitHub for new releases. Manual check is always available via Help → Check for Updates. |
| **Machine model** | PFAFF Creative 7570, 7560, 7562, 7550, 1475 CD | Selects the connected machine. Affects the serial protocol and which machine commands are enabled. |
| **COM port** | List of available ports | The serial port the machine is connected to. Use the **Refresh** button to update the list if the machine is connected after the dialog was opened. |
| **High-speed mode** | On / Off | Enables a two times faster data transfer. Not available for PFAFF Creative 1475 CD. |
| **Test Connection** | Button | Opens the port and queries the machine, so a cable, port or model problem shows up before you start a transfer. |

---

## Display Preferences — 9mm / MAXI Stitches

<img src="https://github.com/user-attachments/assets/397df04a-b81a-4fef-a0cf-e713e7fc4aa2" />

These settings control how 9mm and MAXI patterns are rendered on the canvas.

| Setting | Options | Description |
|---------|---------|-------------|
| **Line color** | Color picker | Color of the lines connecting stitch points |
| **Line width** | Fine / Medium / Thick / Very Thick | Thickness of connecting lines |
| **Stitch point color** | Color picker | Fill color of stitch point circle markers |
| **Stitch point size** | Small / Medium / Large | Diameter of stitch point markers |
| **Show stitch points by default** | Checkbox | Whether stitch point markers are visible when a pattern is opened |
| **Grid color** | Color picker | Color of the grid lines |
| **Show grid by default** | Checkbox | Whether the grid is visible when a pattern is opened |
| **Background** | Color picker | Canvas background colour behind the pattern |

---

## Display Preferences — Embroidery (Hoop Designs)

Separate display settings for Small Hoop and Large Hoop designs, so each design category can have
its own look.

| Setting | Options | Description |
|---------|---------|-------------|
| **Line width** | Fine / Medium / Thick / Very Thick | Thickness of connecting lines |
| **Stitch point size** | Small / Medium / Large | Diameter of stitch point markers |
| **Show stitch points by default** | Checkbox | Default visibility of stitch point markers |
| **Grid color** | Color picker | Color of the grid lines (one line per millimetre) |
| **Show grid by default** | Checkbox | Default visibility of the grid |
| **Background** | Color picker | Canvas background colour behind the embroidery |

---

## Thread Palette

The **Thread Palette** group selects the 16 thread colours that are offered for new threads and
used when a design arrives without a colour table.

| Setting | Options | Description |
|---------|---------|-------------|
| **Default palette** | VGA palette / Pastel colors | Colour set used for the palette bar, the palette editor and imported designs that carry no colours |
| **Colors** | Preview strip | Shows the colours of the selected palette |

See [[Colors|Thread Colors and Palette]].

---

## Restoring Defaults

The **Restore Defaults** button resets all display settings and the default palette to their factory
values. General settings (machine model, COM port, language, update check) and Extended settings
are not affected.

---

## Extended Preferences

### Memory Card

| Setting | Options | Description |
|---------|---------|-------------|
| **Always ask for filename** | Checkbox | When enabled, a filename prompt is always shown before writing a pattern to a memory card. The dialog is pre-filled with the current document name if available. Accents are folded and characters the machine cannot store are dropped. |

### Developer options

| Setting | Options | Description |
|---------|---------|-------------|
| **Log communication** | Checkbox | Creates log files in the `/logs/` directory with detailed records of all serial communication. If you experience problems with communication with your sewing machine, please enable this option, work a while with the application until you experience some errors and then send content of `/logs/` directory to the developer: <img width="161" height="17" alt="mail" src="https://github.com/user-attachments/assets/7d81cc98-e343-4d55-b6ad-a06b17502218" /> |

---

## Applying Changes

Click **OK** to save the preferences and apply them immediately to the open pattern. Click **Cancel** to discard any changes.

Preferences are stored in the application configuration file and persist across sessions.

> **Note:** Changing the language requires restarting the application for the new language to take effect.

---

## Next Steps

- [[Machine Communication]] — configure the serial port for machine connection.
- [[Memory Card]] — work with patterns stored on a memory card.
- [[View and Zoom]] — toggle grid and stitch points on the fly without opening Preferences.
