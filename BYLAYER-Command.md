# BYLAYER (Command)

<img src="images/icons/bylayer.svg" width="32" alt="">

Sets the current colour for new objects to ByLayer.

| | |
|---|---|
| **Command** | `BYLAYER` |
| **Web app** | Available |
| **Since** | 0.1.0 |

## Usage
1. Run `BYLAYER`. There are no prompts.
2. New objects you draw from now on take their colour from their layer. The command line confirms "Object colour set to ByLayer."

## Notes
- Existing objects are not changed. To reset the properties of existing objects to ByLayer, use [`SETBYLAYER`](SETBYLAYER-Command).
- Only the colour is changed; the current linetype and lineweight stay as they are.
- To pick another current colour, use [`COLOR`](COLOR-Command).

## Related

[`COLOR`](COLOR-Command) · [`SETBYLAYER`](SETBYLAYER-Command) · [`LAYER`](LAYER-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
