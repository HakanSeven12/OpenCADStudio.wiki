# CENTERDISASSOCIATE (Command)

<img src="images/icons/centerline.svg" width="32" alt="">

Detaches center marks and centerlines from the objects they were created on, so they no longer follow them.

| | |
|---|---|
| **Command** | `CENTERDISASSOCIATE` |
| **Web app** | Available |
| **Since** | 0.9.8 |

## Usage
1. Select the center marks or centerlines, or run `CENTERDISASSOCIATE` and select them at "Select center objects to disassociate:".
2. Press Enter. The command reports how many center objects were disassociated.

## Notes
- After this, moving or changing the circle, arc or lines no longer updates the center object.
- Only center marks and centerlines are taken from the selection; other objects are ignored.
- To attach a center object again, use [`CENTERREASSOCIATE`](CENTERREASSOCIATE-Command).

## Related

[`CENTERREASSOCIATE`](CENTERREASSOCIATE-Command) · [`CENTERRESET`](CENTERRESET-Command) · [`CENTERMARK`](CENTERMARK-Command) · [`CENTERLINE`](CENTERLINE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
