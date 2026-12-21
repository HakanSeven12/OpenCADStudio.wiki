# HPSCALE (System Variable)

Sets the scale a new hatch pattern starts with.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Not saved |
| **Default** | 1.0 |
| **Since** | 2026.52.0 |

## Values
A positive number. Zero or a negative number is refused.

## Notes
- Typed alone, it asks for the new value. `SETVAR HPSCALE value` sets it directly.
- When you change it in [`HATCH`](HATCH-Command), the variable takes that value.
- It lasts for the current session only.

## Related

[`HATCH`](HATCH-Command) · [`HPNAME`](HPNAME-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
