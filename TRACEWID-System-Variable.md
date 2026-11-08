# TRACEWID (System Variable)

Holds the default width of traces.

| | |
|---|---|
| **Type** | Real |
| **Saved in** | Drawing |
| **Default** | 0.05 |
| **Since** | 0.7.0 |

Any number is accepted.

## Notes
- Stored with the drawing; it does not change anything in Open CAD Studio yet. [`TRACE`](TRACE-Command) asks for its own width.
- When the drawing units are converted, the value is scaled with them.

## Related

[`TRACE`](TRACE-Command)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
