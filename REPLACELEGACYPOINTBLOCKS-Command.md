# REPLACELEGACYPOINTBLOCKS (Command)

Replaces block references that carry a POINT attribute with COGO points.

| | |
|---|---|
| **Command** | `REPLACELEGACYPOINTBLOCKS` |
| **Web app** | Available |
| **Since** | 2026.48.0 |

## Usage
1. Select the point blocks and press Enter.
2. If a point number is already used, choose how to resolve it.

## Notes
- The number comes from the POINT attribute, the elevation from ELEV (else the block's z), the description from DESC; the block is erased.
- A duplicate number can take an offset, be merged, overwrite the existing point, be numbered from a value or take the next free number; the choice can apply to all duplicates.
- The command is one undo step.

## Related

[`CONVERTCADPOINTS`](CONVERTCADPOINTS-Command) · [`CREATEBLOCKSFROMPOINTS`](CREATEBLOCKSFROMPOINTS-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
