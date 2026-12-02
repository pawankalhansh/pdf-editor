# PDF Kit

An all-in-one PDF toolkit that runs as a web app. Upload a PDF and edit, convert, organize, secure or analyze it from one simple interface.

Built with **Python (Flask)** and **PyMuPDF**, with a plain HTML, CSS and JavaScript front end.

## Screenshots

![PDF Kit home: all tools](docs/home.png)

![Merge PDF tool](docs/tool.png)

## Features

**Edit**
- Live text editing: change text directly on the page, keeping font size and color
- Add text, images, signatures, page numbers and watermarks
- Crop pages with interactive handles, or auto-detect margins
- Redact sensitive content
- Decolor: convert a color PDF to clean black and white for printing

**Organize**
- Merge, split, rotate, reorder, delete, extract and insert pages
- Page thumbnails for quick navigation

**Convert**
- PDF to Word, Excel, PowerPoint, images and Markdown
- Word, Excel, PowerPoint, images and HTML to PDF
- PDF to PDF/A for archiving

**Secure and fix**
- Password-protect and unlock PDFs
- Repair damaged PDFs
- View and edit metadata

**Smart tools**
- OCR for scanned PDFs (RapidOCR)
- Fill PDF forms
- Compress file size
- Compare two PDFs
- Summarize and translate PDF text

## Tech stack

| Part | Tools |
|---|---|
| Backend | Python, Flask, Gunicorn |
| PDF engine | PyMuPDF, pymupdf4llm, img2pdf, ReportLab, xhtml2pdf |
| Office formats | python-docx, openpyxl, python-pptx |
| OCR and text | RapidOCR (ONNX Runtime), Sumy, deep-translator |
| Front end | HTML, CSS, JavaScript |

## Run locally

```bash
git clone https://github.com/pawankalhansh/pdf-editor.git
cd pdf-editor
pip install -r requirements.txt
python app.py
```

Then open http://localhost:5000 in your browser.

### Command-line decolor tool

```bash
python decolor_pdf.py input.pdf
python decolor_pdf.py input.pdf --threshold 80 -o output.pdf
```

## Deploy

The repo includes a `render.yaml` for one-click deployment on [Render](https://render.com) (runs `gunicorn app:app`).

## Project structure

```
app.py            Flask routes (API for every tool)
pdf_tools.py      Core PDF processing functions
decolor_pdf.py    Standalone decolor CLI
templates/        HTML page
static/           JavaScript and CSS
test_*.py         Tests
```

## Author

**Pawan Kumar Singh** · Senior Page Layout Designer, building AI-assisted tools
[LinkedIn](https://www.linkedin.com/in/pawankalhansh/) · [GitHub](https://github.com/pawankalhansh)
