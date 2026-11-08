# LAYUNISO (Command)

<img src="images/icons/layers/layuniso.svg" width="32" alt="">

Restores the layers that the last `LAYISO` turned off or locked.

| | |
|---|---|
| **Command** | `LAYUNISO` |
| **Ribbon** | Draw tab › Layers panel |
| **Web app** | Available |
| **Since** | 0.1.3 |

## Usage
1. Run `LAYUNISO`. The layers isolated by the last [`LAYISO`](LAYISO-Command) go back to how they were.

## Notes
- Only settings that still have the value `LAYISO` gave them are restored. If you changed a layer yourself after `LAYISO`, your change is kept.
- If no layers were isolated, the command only reports that.
- The change can be undone.

## Related

[`LAYISO`](LAYISO-Command) · [`LAYON`](LAYON-Command) · [`LAYULK`](LAYULK-Command) · [`LAYERS`](LAYERS-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
