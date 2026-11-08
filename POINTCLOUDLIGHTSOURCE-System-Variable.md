# POINTCLOUDLIGHTSOURCE (System Variable)

Sets the light used to shade point clouds.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 0 (Key and fill light) |
| **Since** | 2026.40.1 |

## Values
| Value | Meaning |
|---|---|
| 0 | A key light from the upper left and a fill light from the lower right. |
| 1 | One light from above. |

## Notes
- The lights follow the view.
- It has an effect only when [`POINTCLOUDLIGHTING`](POINTCLOUDLIGHTING-System-Variable) is 1 or 2.

## Related

[`POINTCLOUDLIGHTING`](POINTCLOUDLIGHTING-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
