# PICKBOX (System Variable)

Sets the size of the pick box at the cursor and how close a click must be to select an object.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Program settings |
| **Default** | 3 |
| **Since** | 0.9.5 |

## Values
Accepted values are whole numbers from 0 to 50. Larger numbers make a bigger box and a wider click area. 0 hides the box, but a click right on an object still selects it.

## Notes
- The number is a size step, not an exact pixel count.
- Set it in [`OPTIONS`](OPTIONS-Command) with the "Pick box size" slider in the Selection section.

## Related

[`APERTURE`](APERTURE-System-Variable) · [`PICKADD`](PICKADD-System-Variable) · [`PICKDRAG`](PICKDRAG-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
