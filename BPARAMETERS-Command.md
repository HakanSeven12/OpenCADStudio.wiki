# BPARAMETERS (Command)

Opens or closes the Parameters Manager panel, which lists the parameters of the block open in the Block Editor.

| | |
|---|---|
| **Command** | `BPARAMETERS` |
| **Web app** | Available |
| **Since** | 2026.44.0 |

## Usage
1. Run the command. If the Parameters Manager is closed, it opens. If it is already open, it closes.

## Notes
- The panel lists the parameters of the block that is open in the Block Editor, with the columns **Name**, **Expression**, **Value**, **Type**, **Show**, **Order** and **Description**. Outside the Block Editor the list is empty.
- You can edit values and expressions in the list, filter it, and right-click the header to show or hide columns.
- A distance or position typed in the list is a length in the drawing's unit, and a unit name converts (`2cm`). An angle is in degrees, and a unit name converts (`100g`).
- You can run this command while another command is active; the running command keeps going.
- In the Block Editor, [`PARAMETERS`](PARAMETERS-Command) opens the same panel.

## Related

[`BPARAMETERSCLOSE`](BPARAMETERSCLOSE-Command) · [`PARAMETERS`](PARAMETERS-Command) · [`BPARAMETER`](BPARAMETER-Command) · [`BEDIT`](BEDIT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
