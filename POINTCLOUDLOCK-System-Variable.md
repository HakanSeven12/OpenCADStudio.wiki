# POINTCLOUDLOCK (System Variable)

Sets whether new point clouds are attached locked.

| | |
|---|---|
| **Type** | On/Off (0/1) |
| **Saved in** | Drawing |
| **Default** | 0 (Unlocked) |
| **Since** | 2026.40.1 |

## Values
| Value | Meaning |
|---|---|
| 0 | New point clouds are attached unlocked. |
| 1 | New point clouds are attached locked. |

## Notes
- It is used by [`POINTCLOUDATTACH`](POINTCLOUDATTACH-Command) when the attach options do not set the lock.

## Related

[`POINTCLOUDATTACH`](POINTCLOUDATTACH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
