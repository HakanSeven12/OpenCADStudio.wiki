# GCHIDE (Command)

Hides the geometric constraint bars of the selected objects.

| | |
|---|---|
| **Command** | `GCHIDE` |
| **Ribbon** | Parametric tab › Geometric panel |
| **Web app** | Available |
| **Since** | 2026.41 |

## Usage
1. Select objects, then press Enter. If objects are already selected, this step is skipped.

The command line reports how many constraint indicators were updated.

## Notes
- Only geometric constraints are affected. Use [`DCHIDE`](DCHIDE-Command) for dimensional constraints.
- The constraints stay in the drawing and keep working; only their bars are hidden.

## Related

[`GCSHOW`](GCSHOW-Command) · [`GCHIDEALL`](GCHIDEALL-Command) · [`GCSHOWALL`](GCSHOWALL-Command) · [`GCRESET`](GCRESET-Command) · [`DCHIDE`](DCHIDE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
