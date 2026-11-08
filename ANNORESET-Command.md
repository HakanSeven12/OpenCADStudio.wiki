# ANNORESET (Command)

<img src="images/icons/sync.svg" width="32" alt="">

Moves the other scale representations of annotative objects back to the position they have at the current annotation scale.

| | |
|---|---|
| **Command** | `ANNORESET` |
| **Ribbon** | Annotate tab › Annotation Scaling panel |
| **Web app** | Available |
| **Since** | 2026.41 |

## Usage
1. Select the annotative objects, or run the command with objects already selected.
2. Press Enter to finish the selection.

The command copies the position of the representation shown at the current annotation scale to every other scale representation of each object.

## Notes
- Only objects that have more than one annotation scale are changed. If none of the selected objects has alternate scale representations, a message says so and nothing changes.
- Objects on locked layers are skipped.
- The command line reports how many objects were synchronized. You can undo the change.
- On the ribbon the tool is labelled **Sync Scale Positions**.

## Related

[`ANNOUPDATE`](ANNOUPDATE-Command) · [`OBJECTSCALE`](OBJECTSCALE-Command) · [`ANNOSCALE`](ANNOSCALE-Command) · [`SCALELISTEDIT`](SCALELISTEDIT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
