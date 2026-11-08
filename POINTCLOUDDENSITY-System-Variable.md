# POINTCLOUDDENSITY (System Variable)

Sets the percentage of the point limit that point clouds show.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 15 |
| **Since** | 2026.40.1 |

## Values
Accepted values are whole numbers from 1 to 100.

## Notes
- The number of points shown for a cloud is this percentage of [`POINTCLOUDPOINTMAX`](POINTCLOUDPOINTMAX-System-Variable), scaled by [`POINTCLOUDLOD`](POINTCLOUDLOD-System-Variable) in tenths. A larger cloud shows every n-th point.

## Related

[`POINTCLOUDPOINTMAX`](POINTCLOUDPOINTMAX-System-Variable) · [`POINTCLOUDLOD`](POINTCLOUDLOD-System-Variable) · [`POINTCLOUDRTDENSITY`](POINTCLOUDRTDENSITY-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
