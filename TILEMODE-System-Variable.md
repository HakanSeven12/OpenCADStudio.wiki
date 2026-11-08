# TILEMODE (System Variable)

Switches between model space and the paper layouts.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 1 (Model) |
| **Since** | 2026.38 |

## Values
| Value | Meaning |
|---|---|
| 0 | A paper layout is current |
| 1 | The Model tab is current |

## Notes
- The value follows the current layout tab. Clicking a layout tab changes it.
- Setting 0 opens the paper layout that was last current, else the first one. A drawing without a paper layout refuses 0.

## Related

[`CTAB`](CTAB-System-Variable) · [`LAYOUT`](LAYOUT-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
