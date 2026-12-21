# INSERTOBJ (Command)

<img src="images/icons/paste.svg" width="32" alt="">

Embeds a picture or document from a file in the drawing as an OLE object.

| | |
|---|---|
| **Command** | `INSERTOBJ` |
| **Aliases** | `IO` |
| **Ribbon** | Insert tab › Data panel |
| **Web app** | Available |
| **Since** | 2026.44 |

## Usage
1. On Windows, the system Insert Object window opens; choose the file there. On other systems, and in the web app, a file window opens instead.
2. Specify the insertion point (the lower-left corner of the picture).
3. Specify the width: move the cursor to the right and click. The height follows the picture's proportions. Or press Enter to use a default width of one drawing unit per 100 pixels.

## Notes
- The picture or original document is stored inside the drawing, so the drawing file travels alone. The web app embeds pictures only.
- On desktop, a DOCX uses an embedded first-page preview when LibreOffice can produce one, or a file card otherwise. Double-click the object to edit the embedded copy in the default DOCX application.
- Drop a DOCX onto an open drawing and press Enter to choose the default **Embed Word document** action. Choose **Import page** to place a page using DOCXIMPORT, or press Esc to skip the current file.

## Related

[`IMAGEEMBED`](IMAGEEMBED-Command) · [`OLELINKS`](OLELINKS-Command) · [`IMAGEATTACH`](IMAGEATTACH-Command) · [`DOCXIMPORT`](DOCXIMPORT-Command)

---
[Command Reference](Command-Reference) · [System Variables](System-Variables)
