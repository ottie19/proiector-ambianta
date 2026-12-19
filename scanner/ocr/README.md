Fișiere pentru OCR, servite local ca aplicația să nu depindă de alte servere:

- `tesseract.min.js`, `worker.min.js` — tesseract.js 7.0.0 (Apache-2.0), https://github.com/naptha/tesseract.js
- `core/*.wasm.js` — tesseract.js-core (Apache-2.0), doar variantele LSTM
- `lang/*.traineddata.gz` — @tesseract.js-data/ron și /eng, 4.0.0_best_int (Apache-2.0, din tesseract-ocr/tessdata_best)
- fontul invizibil din PDF (GlyphLessFont, base64 în index.html) — `tessdata/pdf.ttf` din tesseract-ocr/tesseract (Apache-2.0)
