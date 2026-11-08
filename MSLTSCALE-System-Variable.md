# MSLTSCALE (System Variable)

Controls whether linetypes in model space are scaled by the current annotation scale.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 1 (On) |
| **Since** | 2026.44.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Model space linetypes ignore the annotation scale. |
| 1 | Model space linetypes are scaled by the annotation scale ([`CANNOSCALE`](CANNOSCALE-System-Variable)). |

## Notes
- A drawing that does not store the value uses 1.

## Related

[`CANNOSCALE`](CANNOSCALE-System-Variable) · [`LTSCALE`](LTSCALE-System-Variable) · [`PSLTSCALE`](PSLTSCALE-System-Variable) · [`CELTSCALE`](CELTSCALE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
