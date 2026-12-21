# DIMDIAMETER (Command)

Creates a diameter dimension for a circle or an arc.

| | |
|---|---|
| **Command** | `DIMDIAMETER` |
| **Aliases** | `DDI` |
| **Ribbon** | Annotate tab › Dimensions panel |
| **Web app** | Available |
| **Since** | 0.1.3 |

## Usage
1. Select an arc or a circle.
2. Move the cursor to place the dimension line, or type an option. The line runs across the circle through the cursor.
3. Click to place the dimension. The command ends.

## Options
| Option | What it does |
|---|---|
| **MText** (`M`) | Opens the text editor so you can replace or add to the measured text. |
| **Text** (`T`) | Asks for the dimension text. Leave it blank, or type `<>`, to use the measured value. |
| **Angle** (`A`) | Asks for the angle of the dimension text, in the drawing's angle unit ([`AUNITS`](AUNITS-System-Variable)). |

## Notes
- The measured value gets the diameter symbol.
- The dimension is associated with the picked object (see [`DIMASSOC`](DIMASSOC-System-Variable)).
- The dimension uses the current dimension style.

## Related

[`DIMRADIUS`](DIMRADIUS-Command) · [`DIMJOGGED`](DIMJOGGED-Command) · [`DIMCENTER`](DIMCENTER-Command) · [`DIMSTYLE`](DIMSTYLE-Command) · [`DIM`](DIM-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
