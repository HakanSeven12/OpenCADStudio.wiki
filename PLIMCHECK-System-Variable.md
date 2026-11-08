# PLIMCHECK (System Variable)

Turns limits checking on or off for the current paper space layout.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 0 (Off) |
| **Since** | 0.7.0 |

## Values
| Value | Meaning |
|---|---|
| 0 | Points outside the layout limits are accepted. |
| 1 | Points outside the layout limits are refused with "Outside limits." |

## Notes
- Each layout keeps its own value.
- [`LIMITS`](LIMITS-Command) ON or OFF in a layout sets this value. In model space it sets [`LIMCHECK`](LIMCHECK-System-Variable) instead.

## Related

[`LIMCHECK`](LIMCHECK-System-Variable) · [`LIMITS`](LIMITS-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
