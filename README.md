# PDF to PNG Converter

A small Python desktop tool with a Tkinter GUI that converts every PDF in a chosen folder to PNG images.

From `pdf2png.py`: pick a directory with the **Select** button; the tool creates a `toPNG/` folder inside it and converts each `*.pdf` page to PNG using `pdf2image` (Poppler), looking for Poppler binaries in the bundled `bin/` folder.

## Requirements

- Python 3
- `pdf2image` (and Pillow) — `pip install pdf2image Pillow`
- Poppler (the repo includes a `bin/` folder used as the Poppler path)

## Running

```bash
python3 pdf2png.py
```

## License

MIT — see [LICENSE](LICENSE).
