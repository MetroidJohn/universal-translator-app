# Language downloads for the Universal Translator app

The app fetches these files once, when a language is picked for Scan. Everything then runs on the phone.

- Reading: [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) PP-OCRv6 models (Apache 2.0), converted by [RapidOCR](https://github.com/RapidAI/RapidOCR) (Apache 2.0), and [Tesseract](https://github.com/tesseract-ocr/tessdata_fast) language files (Apache 2.0).
- French, Japanese, Chinese, Hindi, Bengali, Vietnamese and Arabic to English: [Mozilla's translation models](https://github.com/mozilla/firefox-translations-models) (MPL 2.0), converted to ONNX with the weights unchanged.
- Punjabi to English: [IndicTrans2](https://github.com/AI4Bharat/IndicTrans2) distilled 200M by AI4Bharat (MIT, notice below), converted to ONNX and stored in 8 bits.

## IndicTrans2 license

Temporary Redirect. Redirecting to /api/resolve-cache/models/Raghavan/indictrans2-indic-en-dist-200M/d7b3cdf33a8eb73518c8c12976ec822bc5de6892/LICENSE?%2FRaghavan%2Findictrans2-indic-en-dist-200M%2Fresolve%2Fmain%2FLICENSE=&etag=%2203070285be3aab2c5603737115bb71df3f7bbdf5%22