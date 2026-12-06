# Yardımcı Göz

**Accessible Document Assistant**
Personal project · Accessibility

An accessibility-focused web app that helps elderly and visually impaired users understand complex documents. The user
photographs a document, gets a plain-language Turkish summary, then listens to it or asks questions by voice.

*Yardımcı Göz means "Helpful Eye" in Turkish.*

## The problem

Many older people find official documents hard to read: utility bills, prescriptions and legal notices use complex
language and small print. Yardımcı Göz turns a photo of such a document into a short, plain explanation and answers
follow-up questions about it.

## Features

- Camera and gallery input for document capture.
- OCR in the browser with Tesseract.js (Turkish and English). The image never leaves the browser.
- OCR quality check that warns the user before continuing with a low-confidence scan.
- Plain-Turkish summary from Groq (Llama 3.1 8B). Important dates, deadlines and risks are flagged with 🔴.
- Text-to-speech through Microsoft Edge TTS, with the browser's Web Speech API as an automatic fallback.
- Voice input through Groq Whisper Large V3 Turbo, with the language forced to Turkish.
- Multi-turn Q&A grounded in the document. History is capped at 10 messages to stay within token limits.
- A "Dinle" (listen) button on every AI answer, with in-session audio caching.
- Three font sizes, an image lightbox and WCAG AA color contrast.

## How it works

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript |
| OCR | Tesseract.js 5.1 (`tur+eng`, client-side) |
| LLM | Groq API, `llama-3.1-8b-instant`, through `proxy.php` |
| TTS (primary) | Microsoft Edge TTS over WebSocket, voice `tr-TR-EmelNeural`, through `tts-proxy.php` |
| TTS (fallback) | Web Speech API, `tr-TR` |
| STT | Groq Whisper Large V3 Turbo through `whisper-proxy.php` and the MediaRecorder API |
| Hosting | Any PHP host with cURL (cPanel works) |

**Text-to-speech.** The frontend strips Markdown symbols so that `**` is not read aloud. It sends the text to
`tts-proxy.php`, which streams an MP3 from Edge TTS and returns it as base64. If that fails or times out, the browser's
own speech synthesis takes over.

**Speech-to-text.** The browser records audio, and `whisper-proxy.php` forwards it to Groq Whisper. The voice button
cycles through recording (red pulse), processing (muted blue) and idle.

## Project structure

```
yardimci-goz/
├── index.html           # frontend: UI, OCR, TTS, STT and chat
├── proxy.php            # Groq LLM proxy
├── tts-proxy.php        # Edge TTS proxy (WebSocket to MP3 to base64)
├── whisper-proxy.php    # Groq Whisper STT proxy
├── config.example.php   # template for config.php
└── config.php           # API key and allowed origin (not in version control)
```

## Running it

You need a PHP server with cURL and SSL stream sockets, and a [Groq API key](https://console.groq.com/keys).

```sh
git clone https://github.com/kaanilker/Yardimci-Goz.git
cd Yardimci-Goz
cp config.example.php config.php
# edit config.php: set your Groq API key and the allowed origin
php -S localhost:8000
```

- When developing locally, `ALLOWED_ORIGIN` in `config.php` must be your local address (for example
  `http://localhost:8000`). Otherwise the proxies reject the request.
- Voice input needs HTTPS in production.
- Grant camera and microphone permission when the browser asks.

## Rate limits (Groq free tier)

| Resource | Limit |
|---|---|
| LLM requests | 30 per minute, 14,400 per day |
| Whisper requests | 20 per minute, 2,000 per day |
| Whisper audio | 7,200 s per hour, 28,800 s per day |

## Security and privacy

- Images are processed only in the browser. Only the extracted text goes to the Groq API, through the server proxy.
- `config.php` is in `.gitignore`. Never commit your API key.
- All three proxies accept POST only and check the request origin against `ALLOWED_ORIGIN`.
- The documents are sent to a third-party AI service, so do not use the app for highly sensitive documents.

## Limitations

- `tts-proxy.php` currently turns off SSL peer verification (`verify_peer => false`) for the Edge TTS connection. Turn it
  on in hardened environments.
- The summary comes from a small language model and can be wrong. It does not replace advice from a professional.

## Built with

HTML, CSS, JavaScript, PHP, Tesseract.js, Groq (Llama 3.1 and Whisper), Microsoft Edge TTS.

## License

GPL-2.0. See [`LICENSE`](LICENSE).
