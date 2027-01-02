# Language downloads for the Universal Translator app

The app fetches these files once, when a language is picked for Scan. Everything then runs on the phone.

- Reading: [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) PP-OCRv6 models (Apache 2.0), converted by [RapidOCR](https://github.com/RapidAI/RapidOCR) (Apache 2.0), and [Tesseract](https://github.com/tesseract-ocr/tessdata_fast) language files (Apache 2.0). Version 2 adds PaddleOCR's PP-OCRv5 readers for Arabic and Hindi (Apache 2.0) and Tesseract's [larger files](https://github.com/tesseract-ocr/tessdata_best) for Punjabi and Bengali (Apache 2.0).
- Reading, version 4 (credits and license text in `reader-4`): PP-OCRv6 and PP-OCRv5 Arabic from PaddleOCR as before; [PG-OCR v1](https://huggingface.co/loay) by loay for Hindi, Bengali, Arabic and Latin letters (Apache 2.0); [Indic Tiny OCR](https://huggingface.co/sulabhkatiyar/indic-tiny-ocr) by sulabhkatiyar (Apache 2.0), made from PP-OCRv5. They were converted to ONNX, stored in half the space, and give their four likeliest letters. `words.bin` holds checksums of words from [wordfreq](https://github.com/rspeer/wordfreq) by Robyn Speer and from the Punjabi [Wikipedia](https://pa.wikipedia.org), and is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Telling languages apart (inside the app): letter counts made from the word lists of [wordfreq](https://github.com/rspeer/wordfreq) by Robyn Speer, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The counts are shared under the same license. The table of traditional and simplified Chinese letters comes from [OpenCC](https://github.com/BYVoid/OpenCC) (Apache 2.0).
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
