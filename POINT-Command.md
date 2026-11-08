# POINT (Command)

<img src="images/icons/point.svg" width="32" alt="">

Places a single point object at the location you pick, then ends.

| | |
|---|---|
| **Command** | `POINT` |
| **Aliases** | `PO` |
| **Ribbon** | Draw tab › Draw panel (slide-out) |
| **Web app** | Available |
| **Since** | 0.1.0 |

## Usage
1. Specify a point. You can click, snap to geometry, or type coordinates.

The point is created and the command ends. To place several points in one go, use [`MULTIPOINT`](MULTIPOINT-Command).

## Notes
- How points look (the marker shape and its size) is set with [`DDPTYPE`](DDPTYPE-Command) or the `PDMODE` and `PDSIZE` variables.

## Related

[`MULTIPOINT`](MULTIPOINT-Command) · [`DDPTYPE`](DDPTYPE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
