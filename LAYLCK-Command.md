# LAYLCK (Command)

<img src="images/icons/layers/laylck.svg" width="32" alt="">

Locks the layers of the objects you select.

| | |
|---|---|
| **Command** | `LAYLCK` |
| **Ribbon** | Draw tab › Layers panel |
| **Web app** | Available |
| **Since** | 0.1.0 |

## Usage
1. Select objects. If objects are already selected, their layers are locked at once.
2. Otherwise, at the `Select objects:` prompt, pick the objects and press Enter.
3. The layers of those objects are locked.

## Notes
- Objects on a locked layer stay visible and can be snapped to, but they cannot be selected or edited. They are drawn faded.
- To unlock layers, use [`LAYULK`](LAYULK-Command).
- The change can be undone in one step.

## Related

[`LAYULK`](LAYULK-Command) · [`LAYFRZ`](LAYFRZ-Command) · [`LAYOFF`](LAYOFF-Command) · [`LAYERS`](LAYERS-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
