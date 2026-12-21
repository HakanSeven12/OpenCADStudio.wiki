# 3DORBIT (Command)

Turns on orbit mode so that dragging in the drawing area rotates the 3D view.

| | |
|---|---|
| **Command** | `3DORBIT` |
| **Aliases** | `3O` · `ORBIT` |
| **Ribbon** | View tab › Navigate panel |
| **Web app** | Available |
| **Since** | 0.1.0 |

## Usage
1. Start the command. The cursor changes to the orbit cursor.
2. Drag in the drawing area to rotate the view.
3. Press Esc to leave orbit mode.

## Notes
- Starting another command also ends orbit mode.
- Only the view changes; no objects are modified.
- A paper-space sheet stays in top view; orbit has no effect on it.
- While [`PLANLOCK`](PLANLOCK-System-Variable) locks the view to the drafting plane, `3DORBIT` asks first: **Allow once** or **Unlock**.

## Related

[`PAN`](PAN-Command) · [`ZOOM`](ZOOM-Command) · [`NAVVCUBE`](NAVVCUBE-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
