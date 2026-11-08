# OCCONSTRAINT (Command)

<img src="images/icons/constrain/point_on_curve.svg" width="32" alt="">

Adds a point-on-curve constraint that keeps a point of one object on another object.

| | |
|---|---|
| **Command** | `OCCONSTRAINT` |
| **Web app** | Available |
| **Since** | 2026.37 |

## Usage
1. Select exactly one object: the line or circle the point should stay on.
2. Run the command. If nothing is selected, it asks you to select the object first.
3. Specify point. Pick the point on another object, such as a line end point.
4. The constraint is added and the point moves onto the selected object.

## Notes
- If you select more than one object, the selection is cleared and a message asks you to select exactly one.

## Related

[`CPCONSTRAINT`](CPCONSTRAINT-Command) · [`MPCONSTRAINT`](MPCONSTRAINT-Command) · [`DELCONSTRAINT`](DELCONSTRAINT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
