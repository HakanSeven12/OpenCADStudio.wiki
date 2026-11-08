# BCONSTATUSMODE (System Variable)

Colors objects in the Block Editor by how far they are constrained.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Not saved |
| **Default** | 0 (Off) |
| **Since** | 2026.44 |

## Values
| Value | Meaning |
|---|---|
| 0 | Objects keep their normal colors |
| 1 | Objects are colored by constraint status: unconstrained, partially constrained, fully constrained, or over-constrained |

You can also type TOGGLE to switch the value.

## Notes
- It works only while the Block Editor is open, and is turned off again each time the Block Editor opens a block.
- The four status colors are set in the [`BESETTINGS`](BESETTINGS-Command) dialog.

## Related

[`BEDIT`](BEDIT-Command) · [`BESETTINGS`](BESETTINGS-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
