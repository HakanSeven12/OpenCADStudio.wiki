# REVCLOUDGRIPS (System Variable)

Controls which grips a selected revision cloud shows.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Program settings |
| **Default** | 1 (On) |
| **Since** | 2026.44.0 |

## Values
| Value | Meaning |
|---|---|
| 0 (OFF) | One grip on every vertex of the cloud. |
| 1 (ON) | Grips on the corners of the cloud's path only (or the center and quadrants of a circular cloud). |

## Notes
- You can type 0/1 or OFF/ON.
- Clouds that are already selected change their grips at once.
- If the path of a cloud cannot be read back, it shows a grip on every vertex even when this is on.

## Related

[`REVCLOUD`](REVCLOUD-Command) · [`REVCLOUDCREATEMODE`](REVCLOUDCREATEMODE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
