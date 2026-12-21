# XNOTIFYTIME (System Variable)

Sets how many minutes pass between the checks for attached drawing references changed on disk.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 5 |
| **Since** | 2026.49 |

## Values
| Value | Meaning |
|---|---|
| 1 to 10080 | Minutes between two checks |

## Notes
- The checks run only while [`XREFNOTIFY`](XREFNOTIFY-System-Variable) is not 0.

## Related

[`XREFNOTIFY`](XREFNOTIFY-System-Variable) · [`XREF`](XREF-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
