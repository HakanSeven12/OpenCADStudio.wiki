# CANNOSCALE (System Variable)

Sets the current annotation scale, which sizes annotative objects.

| | |
|---|---|
| **Type** | String |
| **Saved in** | Drawing |
| **Default** | 1:1 |
| **Since** | 0.7.0 |

## Values
A scale from the drawing's scale list, such as 1:50 or 2:1, or a plain factor.

## Notes
- [`ANNOSCALE`](ANNOSCALE-Command) sets the same value. Typing `CANNOSCALE` alone starts the same prompt.
- When [`ANNOAUTOSCALE`](ANNOAUTOSCALE-System-Variable) is on, a new scale is also added to existing annotative objects.

## Related

[`ANNOSCALE`](ANNOSCALE-Command) · [`ANNOALLVISIBLE`](ANNOALLVISIBLE-System-Variable) · [`ANNOAUTOSCALE`](ANNOAUTOSCALE-System-Variable) · [`MSLTSCALE`](MSLTSCALE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
