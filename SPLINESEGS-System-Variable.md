# SPLINESEGS (System Variable)

Sets how many segments each span of a spline-fit polyline is drawn with.

| | |
|---|---|
| **Type** | Integer |
| **Saved in** | Drawing |
| **Default** | 8 |
| **Since** | 0.7.0 |

## Values
Any whole number. A negative value is used as its positive size; 0 counts as 1.

## Notes
- Used when a 2D polyline is fitted as a Quadratic or Cubic spline from the Fit/Smooth row of the Properties panel, and when such a polyline is fitted again after an edit.

## Related

[`PEDIT`](PEDIT-Command) · [`SPLFRAME`](SPLFRAME-System-Variable) · [`SPLINETYPE`](SPLINETYPE-System-Variable)

---
[System Variables](System-Variables) · [Command Reference](Command-Reference)
