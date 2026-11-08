# LAYMCUR (Command)

<img src="images/icons/layers/laymcur.svg" width="32" alt="">

Makes the layer of an object you pick the current layer.

| | |
|---|---|
| **Command** | `LAYMCUR` |
| **Ribbon** | Draw tab › Layers panel |
| **Web app** | Available |
| **Since** | 0.1.0 |

## Usage
1. Select an object. If objects are already selected, the layer of the first one becomes current at once.
2. Otherwise, at the `Select objects:` prompt, pick one object. The command finishes on the first pick.
3. The command line reports the new current layer.

## Notes
- New objects are drawn on the current layer.

## Related

[`LAYERS`](LAYERS-Command) · [`LAYCUR`](LAYCUR-Command) · [`LAYER`](LAYER-Command) · [`LAYMATCH`](LAYMATCH-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
