# FACETERDEVNORMAL (System Variable)

Sets the largest angle, in degrees, between neighbouring faces when MESHSMOOTH tessellates a solid, surface or region.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Not saved |
| **Default** | 40 |
| **Since** | 2026.48.0 |

The accepted range is 0 to 91.

## Notes
- The prompt shows plain degrees, with all the decimal places that LUPREC sets, whatever the drawing's angle unit. A typed number is degrees too; an angle unit name converts (`50g` is 45).

## Related

[`FACETERDEVSURFACE`](FACETERDEVSURFACE-System-Variable) · [`MESHOPTIONS`](MESHOPTIONS-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
