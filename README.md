# PDF Tools

A simple desktop app for working with PDF and Word documents.
Add your files, preview them, and convert between formats in one click.

## Features

- **Add files**: use the *Add Files* button or menu, or drag and drop files onto the window
- **Preview**: see the first page of a PDF, or the text of a Word document
- **PDF → Word**: turn a PDF into an editable `.docx` file
- **Word → PDF**: turn a `.docx` or `.doc` file into a PDF

Converted files are saved **next to the original file** and added to the file list automatically.

## Layout

```
┌──────────────┬──────────────────┬─────────────────────────┐
│ Add Files    │ report.pdf       │                         │
│ Remove File  │ notes.docx       │     Preview of the      │
│ PDF → Word   │ report.docx      │     selected file       │
│ Word → PDF   │                  │                         │
└──────────────┴──────────────────┴─────────────────────────┘
```

All actions are also in the menu bar: **File**, **Convert** and **Help**.

## Getting Started

### Requirements

- Python 3.10+
- [LibreOffice](https://www.libreoffice.org/download/): only needed for **Word → PDF**

### Installation

```bash
git clone https://github.com/PatrickRymTECH/PDF-tools-.git
cd PDF-tools-

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

### Run

```bash
python main.py
```

## 📖 How to Use

1. Click **Add Files**, or drag PDF/Word files into the window.
2. Click a file in the list to preview it.
3. With a file selected, click **PDF → Word** or **Word → PDF**.
4. The new file shows up in the list, saved in the same folder as the original.

## 📁 Project Structure

```
PDF-tools-/
├── main.py            # The window: menu, file list, preview
├── converter.py       # pdf_to_word() and word_to_pdf()
├── requirements.txt
└── README.md
```

## 🧰 Built With

- [PySide6](https://doc.qt.io/qtforpython/): the GUI (Qt for Python)
- [pdf2docx](https://github.com/dothinking/pdf2docx): PDF → Word conversion
- [PyMuPDF](https://pymupdf.readthedocs.io/): PDF previews
- [python-docx](https://python-docx.readthedocs.io/): Word previews
- [LibreOffice](https://www.libreoffice.org/): Word → PDF conversion

## 🗺️ Roadmap

- [ ] Merge PDFs
- [ ] Split PDFs
- [ ] Compress PDFs
- [ ] Rotate pages

## ⚠️ Notes

- Converting a scanned PDF (an image of text) gives a Word file with images, not editable text.
- Complex layouts may not look exactly the same after conversion.
- If a file with the same name already exists, it will be overwritten.
