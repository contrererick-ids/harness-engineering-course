# Document Processing

## Learning Objectives

- Extract text and structure from PDFs, scans, and office documents.
- Use OCR and vision-language models for difficult documents.
- Build extraction and classification pipelines with validation.

## Theory

### Toolbox

| Need | Tools |
|---|---|
| Digital PDFs | `pypdf`, `pdfplumber` (tables), PyMuPDF |
| Layout-aware conversion to Markdown | **Docling** (IBM), **Marker**, MinerU, Unstructured, MarkItDown (Microsoft) |
| OCR | Tesseract, PaddleOCR, docTR; cloud OCR |
| VLM-based parsing | Send page images to a vision LLM (free tiers or local VLMs; Module 5.09) |
| Office files | `python-docx`, `openpyxl`, MarkItDown |

### Pipeline

```
ingest → detect type → (OCR if scanned) → convert to Markdown/structured text
      → classify document type → extract fields (schema) → validate (business rules)
      → human review queue for low-confidence results → store/export
```

**Confidence routing:** auto-accept when validations pass; send the rest to human review.

## Practice

### 🧪 Lab: Receipt/Invoice Processor

Collect 15 receipts or invoices (your own, photographed, or public samples). Convert them with Docling or Marker (scanned ones with OCR or a VLM). Extract `{vendor, date, total, currency, items[]}` with a schema. Validate (item sum vs. total; date format). Report the field accuracy and how many needed review.

## Key Takeaways

- Convert documents to clean Markdown first; extract with schemas; validate; route the uncertain cases to humans.
- VLMs handle messy layouts that OCR + rules miss.

## References

- [Docling](https://github.com/docling-project/docling), [Marker](https://github.com/datalab-to/marker), [MarkItDown](https://github.com/microsoft/markitdown).
- Tesseract and PaddleOCR documentation.
