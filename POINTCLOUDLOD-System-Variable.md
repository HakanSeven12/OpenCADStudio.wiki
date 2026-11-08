# POINTCLOUDLOD (System Variable)

Sets the level of detail of point clouds in tenths.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 10 (Full detail) |
| **Since** | 2026.40.1 |

## Values
Accepted values are whole numbers from 1 to 10.

## Notes
- The number of points shown is scaled by this value divided by 10. With 5, half as many points are shown as with 10.

## Related

[`POINTCLOUDDENSITY`](POINTCLOUDDENSITY-System-Variable) · [`POINTCLOUDPOINTMAX`](POINTCLOUDPOINTMAX-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
