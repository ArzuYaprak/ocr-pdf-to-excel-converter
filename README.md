# PDF OCR to Spreadsheet — Notebook Prototype

Notebook prototype for rasterizing PDFs, extracting Turkish text with Tesseract and preparing spreadsheet output.

**Türkçe:** PDF sayfalarını görüntüye dönüştürüp Tesseract ile Türkçe metin çıkaran, Excel dönüşümü için başlangıç kodu içeren notebook.

## Technology

Python · Jupyter / Colab · Tesseract · Poppler · OpenCV · pandas · openpyxl

## What it demonstrates

- Rasterize PDF pages at 300 DPI with pdf2image.
- Apply grayscale conversion and Otsu thresholding.
- Run Turkish OCR and attempt whitespace-based column splitting.
- Include CSV-to-XLSX conversion code.

## Getting started

Open [`MidtermProject_P2.ipynb`](MidtermProject_P2.ipynb) in Google Colab or Jupyter. Supply an input PDF and update `pdf_path`, currently `/content/onepage.pdf`. Install Poppler, the Tesseract executable and Turkish language data (`tur`) in the runtime, plus the Python packages imported by the notebook.

The notebook includes Linux/Colab installation cells; they are not Windows PowerShell commands.

## Code map

- [`MidtermProject_P2.ipynb`](<MidtermProject_P2.ipynb>): OCR workflow and spreadsheet conversion prototype

## Current scope

The current notebook references `csv_output_path` without defining it or writing the intermediate CSV. Complete that step before the Excel/download cells can run. Table conversion uses only the first extracted page and a whitespace heuristic; it does not preserve arbitrary table layout.
