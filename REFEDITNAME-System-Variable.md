# REFEDITNAME (System Variable)

Shows the name of the block or reference being edited in place.

| | |
|---|---|
| **Type** | String read-only |
| **Saved in** | Not saved |
| **Default** | "" (empty) |
| **Since** | 2026.44 |

## Notes
- It is empty when no in-place edit is running.
- [`REFEDIT`](REFEDIT-Command) starts an in-place edit and [`REFCLOSE`](REFCLOSE-Command) ends it.

## Related

[`REFEDIT`](REFEDIT-Command) · [`REFCLOSE`](REFCLOSE-Command) · [`BLOCKSTATE`](BLOCKSTATE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
