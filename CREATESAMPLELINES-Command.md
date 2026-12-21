# CREATESAMPLELINES (Command)

Creates a sample line group with sample lines along an alignment.

| | |
|---|---|
| **Command** | `CREATESAMPLELINES` |
| **Web app** | Available |
| **Since** | 2026.47 |

## Usage
1. Select an alignment.
2. Select the TIN surfaces to sample, or press Enter for none.
3. Specify the increment between sample lines.
4. Specify the swath width on each side of the alignment.

## Notes
- Sample lines are placed at the alignment's start, every increment, and at its end.
- The TIN surfaces you select are sampled (press Enter to sample none); their sections hold no points until they are updated.

## Related

[`CREATEALIGNMENT`](CREATEALIGNMENT-Command) · [`CREATESURFACE`](CREATESURFACE-Command) · [`CREATECORRIDOR`](CREATECORRIDOR-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
