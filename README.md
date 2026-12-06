# PDF Quiz App

Upload a PDF containing multiple-choice questions and practice them in a clean, mobile-friendly quiz interface.

**Color palette** (from the provided swatches):
- Sustainable Linen `#FAF3E1` — main background (milk white)
- Recycled Cotton `#F5E7C6` — cards & soft surfaces
- Electric Tangerine `#FF6D1F` — primary accent / buttons / timer
- Black Hole `#222222` — text

## Features
- Drag-and-drop or click to upload PDF
- Client-side text extraction with PDF.js (no server upload of content)
- Heuristic parser for common MCQ formats (numbered questions + A/B/C/D options)
- Quiz UI inspired by popular exam practice apps
- Timer, progress, score summary
- Demo question included (the “prosperous” antonym example)

## Limitations
- Works best with **text-based** PDFs (not scanned image-only pages)
- Parser is heuristic — complex layouts or unusual numbering may need manual cleanup
- No OCR yet

## Deploy
This is a pure static site. Push to GitHub and connect to Vercel (or any static host).

## Local
Just open `index.html` in a browser (or serve with any static server).
