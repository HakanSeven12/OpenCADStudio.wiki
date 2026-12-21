# XREFNOTIFY (System Variable)

Sets whether you are told that an attached drawing reference changed on disk.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 2 (Report changed references) |
| **Since** | 2026.49 |

## Values
| Value | Meaning |
|---|---|
| 0 | Changed references are not reported |
| 1 | A reference whose file changed since it was loaded is reported on the command line |
| 2 | Same as 1 |

## Notes
- The check runs every [`XNOTIFYTIME`](XNOTIFYTIME-System-Variable) minutes and reports each change once, with how to reload the reference from [`XREF`](XREF-Command).

## Related

[`XNOTIFYTIME`](XNOTIFYTIME-System-Variable) · [`XREF`](XREF-Command) · [`XATTACH`](XATTACH-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
