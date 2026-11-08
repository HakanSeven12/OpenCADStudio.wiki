# PCONSTRAINT (Command)

<img src="images/icons/constrain/parallel.svg" width="32" alt="">

Adds a parallel constraint that keeps one object parallel to another.

| | |
|---|---|
| **Command** | `PCONSTRAINT` |
| **Ribbon** | Parametric tab › Geometric panel |
| **Web app** | Available |
| **Since** | 2026.37 |

## Usage
1. Select the two objects, in order: first the reference object, then the object that moves.
2. Press Enter to finish the selection.

The second object is turned to lie parallel to the first, and the constraint is kept.

## Notes
- If you select the objects before starting the command, the constraint is added at once.
- Exactly two objects are needed. With any other number, an error asks you to select two and run the command again.

## Related

[`GCPARALLEL`](GCPARALLEL-Command) · [`GCPERPENDICULAR`](GCPERPENDICULAR-Command) · [`LCONSTRAINT`](LCONSTRAINT-Command) · [`AUTOCONSTRAIN`](AUTOCONSTRAIN-Command) · [`DELCONSTRAINT`](DELCONSTRAINT-Command) · [`CONSTRAINTBAR`](CONSTRAINTBAR-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
