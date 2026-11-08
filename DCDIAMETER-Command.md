# DCDIAMETER (Command)

<img src="images/icons/constrain/distance.svg" width="32" alt="">

Adds a dimensional constraint for the diameter of a circle or arc.

| | |
|---|---|
| **Command** | `DCDIAMETER` |
| **Ribbon** | Parametric tab › Dimensional panel |
| **Web app** | Available |
| **Since** | 2026.41 |

## Usage
1. Select an arc or circle.
2. Specify the dimension line location.
3. Enter the value, or a name and value such as `dia1=20`. Press Enter to keep the measured value shown in brackets.

The arc or circle changes to match the value you enter.

## Notes
- The value can be a number, an expression, or the name of an existing parameter.
- The new constraint uses the current constraint form, dynamic or annotational. Change it with [`DCFORM`](DCFORM-Command) or [`CCONSTRAINTFORM`](CCONSTRAINTFORM-System-Variable).

## Related

[`DCRADIUS`](DCRADIUS-Command) · [`DIMCONSTRAINT`](DIMCONSTRAINT-Command) · [`PARAMETERS`](PARAMETERS-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
