# HPANG (System Variable)

Sets the angle a new hatch pattern starts with.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Not saved |
| **Default** | 0 |
| **Since** | 2026.52.0 |

## Values
An angle in degrees, kept between 0 and 360.

## Notes
- Typed alone, it asks for the new value. `SETVAR HPANG value` sets it directly.
- When you change it in [`HATCH`](HATCH-Command), the variable takes that value.
- It lasts for the current session only.

## Related

[`HATCH`](HATCH-Command) · [`HPNAME`](HPNAME-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
