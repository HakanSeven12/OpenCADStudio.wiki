# SURFACEASSOCIATIVITY (System Variable)

Controls whether new surfaces stay linked to the objects they were made from.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | New surfaces are independent of their source objects. |
| 1 | New surfaces keep reading their profile (and axis or path), so they follow when you edit those objects. |

## Notes
- Applies to surfaces made with [`EXTRUDE`](EXTRUDE-Command), [`REVOLVE`](REVOLVE-Command), [`SWEEP`](SWEEP-Command) and [`LOFT`](LOFT-Command).
- With [`SWEEP`](SWEEP-Command), the path of a linked surface is kept even when [`DELOBJ`](DELOBJ-System-Variable) would delete it.
- Only 0 or 1 is accepted.

## Related

[`EXTRUDE`](EXTRUDE-Command) · [`REVOLVE`](REVOLVE-Command) · [`SWEEP`](SWEEP-Command) · [`LOFT`](LOFT-Command) · [`DELOBJ`](DELOBJ-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
