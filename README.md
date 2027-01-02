# Language downloads for the Universal Translator app

The app fetches these files once, when a language is picked for Scan. Everything then runs on the phone.

- Reading: [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) PP-OCRv6 models (Apache 2.0), converted by [RapidOCR](https://github.com/RapidAI/RapidOCR) (Apache 2.0), and [Tesseract](https://github.com/tesseract-ocr/tessdata_fast) language files (Apache 2.0).
- French, Japanese, Chinese, Hindi, Bengali, Vietnamese and Arabic to English: [Mozilla's translation models](https://github.com/mozilla/firefox-translations-models) (MPL 2.0), converted to ONNX with the weights unchanged.
- Punjabi to English: [IndicTrans2](https://github.com/AI4Bharat/IndicTrans2) distilled 200M by AI4Bharat (MIT, notice below), converted to ONNX and stored in 8 bits.

## IndicTrans2 license

    MIT License

    Copyright (c) AI4Bharat.

    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:

    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE
