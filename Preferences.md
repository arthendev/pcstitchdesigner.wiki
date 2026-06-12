Open the Preferences dialog via **Settings → Preferences** or the gear icon in the toolbar.

The dialog is divided into three sections: **General**, **Display**, and **Extended**.

---

## General Preferences

<img width="581" height="389" alt="preferences_dialog" src="https://github.com/user-attachments/assets/a80a8138-5526-4fa4-87b1-bf6c24650f8a" />

| Setting | Options | Description |
|---------|---------|-------------|
| **Language** | System Default / English / Deutsch (German) | Sets the UI language. A restart is required for the change to take effect. |
| **Check for Updates** | Weekly / Monthly / Never | How often the application automatically checks GitHub for new releases. Manual check is always available via Help → Check for Updates. |
| **Machine model** | PFAFF Creative 7570, 7550, 1475 CD | Selects the connected machine. Affects the serial protocol and available features. |
| **COM port** | List of available ports | The serial port the machine is connected to. Use the **Refresh** button to update the list if the machine is connected after the dialog was opened. |
| **High-speed mode** | On / Off | Enables a two times faster data transfer. Not available for PFAFF Creative 1475 CD. |

---

## Display Preferences — 9mm / MAXI Stitches

<img width="578" height="405" alt="preferences_dialog_display" src="https://github.com/user-attachments/assets/511393fe-f42a-4289-a849-10926887d716" />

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

---

## Display Preferences — Embroidery (Hoop Designs)

Separate display settings for Small Hoop and Large Hoop designs. The options are similar to the 9mm/MAXI section above, allowing different visual styles for each design category.

| Setting | Options | Description |
|---------|---------|-------------|
| **Line width** | Fine / Medium / Thick / Very Thick | Thickness of connecting lines |
| **Stitch point size** | Small / Medium / Large | Diameter of stitch point markers |
| **Show stitch points by default** | Checkbox | Default visibility of stitch point markers |
| **Grid color** | Color picker | Color of the grid lines |
| **Show grid by default** | Checkbox | Default visibility of the grid |

---

## Restoring Defaults

The **Restore Defaults** button resets all display settings to their factory values. General settings (machine model, COM port, language, update check) and Extended settings are not affected.

---

## Extended Preferences

| Setting | Options | Description |
|---------|---------|-------------|
| **Always ask for filename** | Checkbox | When enabled, a filename prompt is always shown before writing a pattern to a memory card. The dialog is pre-filled with the current document name if available. |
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
