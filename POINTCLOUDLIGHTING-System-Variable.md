# POINTCLOUDLIGHTING (System Variable)

Sets how point clouds are lit in shaded visual styles.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 0 (No lighting) |
| **Since** | 2026.40.1 |

## Values
| Value | Meaning |
|---|---|
| 0 | No lighting. Points show their own color. |
| 1 | Points that face the light are lit. |
| 2 | Points are lit on both sides. |

## Notes
- Lighting works only in shaded visual styles, not in wireframe or hidden styles.
- Only points that carry normals in the point cloud file are shaded.

## Related

[`POINTCLOUDLIGHTSOURCE`](POINTCLOUDLIGHTSOURCE-System-Variable) · [`POINTCLOUDSTYLIZE`](POINTCLOUDSTYLIZE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
