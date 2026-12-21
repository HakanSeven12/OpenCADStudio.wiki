# CENTERRESET (Command)

<img src="images/icons/centerline.svg" width="32" alt="">

Resets center marks and centerlines to the current center settings, undoing length changes made with grips.

| | |
|---|---|
| **Command** | `CENTERRESET` |
| **Web app** | Available |
| **Since** | 0.9.8 |

## Usage
1. Select the center marks or centerlines, or run `CENTERRESET` and select them at "Select center mark or centerline to reset:".
2. Press Enter. The command reports how many center objects were reset.

## Notes
- Centerlines get the extension from [`CENTEREXE`](CENTEREXE-System-Variable) at both ends again, and any lengthening or shortening is removed.
- Center marks get the cross size, gap and extension from [`CENTERCROSSSIZE`](CENTERCROSSSIZE-System-Variable), [`CENTERCROSSGAP`](CENTERCROSSGAP-System-Variable), [`CENTEREXE`](CENTEREXE-System-Variable) and [`CENTERMARKEXE`](CENTERMARKEXE-System-Variable), and any grip changes are removed.
- Only center marks and centerlines are taken from the selection; other objects are ignored.

## Related

[`CENTERMARK`](CENTERMARK-Command) · [`CENTERLINE`](CENTERLINE-Command) · [`CENTERDISASSOCIATE`](CENTERDISASSOCIATE-Command) · [`CENTERREASSOCIATE`](CENTERREASSOCIATE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
