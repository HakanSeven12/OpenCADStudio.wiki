# LAYDEL (Command)

<img src="images/icons/layers/panel.svg" width="32" alt="">

Deletes a layer and erases every object on it.

| | |
|---|---|
| **Command** | `LAYDEL` |
| **Web app** | Available |
| **Since** | 0.7.0 |

## Usage
1. At `LAYDEL  layer to delete:`, type the layer name.
2. The objects on the layer are erased, the layer is removed, and the command line reports how many objects were erased.

You can also type the name after the command, for example `LAYDEL Old-Notes`. Layer names are matched without regard to case.

## Notes
- Layer `0` cannot be deleted.
- The current layer cannot be deleted; make another layer current first.
- A name that is not a layer of the drawing is reported and nothing changes.
- The deletion can be undone.

## Related

[`LAYMRG`](LAYMRG-Command) · [`PURGE`](PURGE-Command) · [`LAYER`](LAYER-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
