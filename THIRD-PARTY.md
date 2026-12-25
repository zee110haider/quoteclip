# Third-party components

| Component | Used for | Licence |
|---|---|---|
| Electron, Chromium, Node.js | Desktop shell | MIT and others |
| FFmpeg (separate program, via ffmpeg-static) | Reading, cutting and converting audio | GPL-3.0-or-later. Source: https://ffmpeg.org and https://github.com/eugeneware/ffmpeg-static |
| sherpa-onnx, ONNX Runtime | Running the speech models | Apache-2.0, MIT |
| Whisper models (OpenAI), downloaded on request | Speech to text | MIT |
| Piper voices, downloaded on request | Reading ebooks aloud | See the MODEL_CARD in each voice folder |
| espeak-ng (pronunciation, inside sherpa-onnx 1.x) | Reading ebooks aloud | GPL-3.0-or-later |
| Bergamot translator | Running the translation models | MPL-2.0 |
| Firefox Translations models en→hi, en→ur (Mozilla) | Translation | MPL-2.0 |
| Jameel Noori Nastaleeq | Urdu typeface, downloaded by the app from the public npm package `jameel-noori`, not included in the installer | Its own notice says only "Free Of Charge For Urdu Lovers"; commercial terms are not stated |
| Princeton WordNet 3.1 (via wordnet-db) | English synonyms, and the word groups behind the Urdu suggestions | WordNet licence |
| Silero VAD | Finding pauses in speech | MIT |
| TipTap, ProseMirror, docx, pdf-lib | Editor and book files | MIT |
| Open Library, Crossref, Internet Archive, Wikipedia, Wiktionary | Online search, only when used | Their own terms; text from Wikipedia and Wiktionary is CC BY-SA |
| React, Vite, fflate, tar-stream, unbzip2-stream | Interface and file handling | MIT |
| Literata, Instrument Sans, Noto Nastaliq Urdu, Tiro Devanagari Hindi | Typefaces | SIL OFL 1.1 |

Before selling QuoteClip as a closed-source app, get the GPL terms of FFmpeg and espeak-ng and the licence of each Piper voice checked. espeak-ng is linked into the speech engine, so it matters more than FFmpeg, which runs as a separate program.
