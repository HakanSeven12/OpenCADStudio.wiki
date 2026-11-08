# GCCOLLINEAR (Command)

<img src="images/icons/constrain/colinear.svg" width="32" alt="">

Applies a collinear constraint that makes two lines lie on the same infinite line.

| | |
|---|---|
| **Command** | `GCCOLLINEAR` |
| **Ribbon** | Parametric tab › Geometric panel |
| **Web app** | Available |
| **Since** | 2026.41 |

## Usage
1. Select exactly two objects, or start the command and select them at the `Select objects:` prompt.
2. The first object is the reference. The second one moves to line up with it.
3. The constraint is applied.

## Notes
- If you select anything other than exactly two objects, you see `Select exactly two entities (first = reference, second = the one that moves), then run this constraint again.`
- [`LCONSTRAINT`](LCONSTRAINT-Command) does the same thing.

## Related

[`LCONSTRAINT`](LCONSTRAINT-Command) · [`GCPARALLEL`](GCPARALLEL-Command) · [`GEOMCONSTRAINT`](GEOMCONSTRAINT-Command) · [`DELCONSTRAINT`](DELCONSTRAINT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
