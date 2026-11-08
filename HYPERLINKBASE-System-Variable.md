# HYPERLINKBASE (System Variable)

Sets the base folder or address that relative hyperlinks in the drawing are resolved against.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | "" (empty: the folder of the drawing itself) |
| **Since** | 2026.44 |

## Values
Any path or address. Type `.` to clear it. When it is empty, relative hyperlinks are resolved against the folder of the drawing (an unsaved drawing has no folder).

## Notes
- Used when you open a hyperlink added with [`HYPERLINK`](HYPERLINK-Command) whose address is relative.
- Changing it can be undone.

## Related

[`HYPERLINK`](HYPERLINK-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
