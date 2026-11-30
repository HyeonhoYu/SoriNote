# SoriNote 소리노트

Live bilingual captions, speaker labels, and AI meeting notes in the browser, powered by your own Gemini API key.

브라우저에서 바로 쓰는 실시간 자막, 번역, 화자 구분, AI 회의록. 내 Gemini API 키로 작동합니다.

**Open the app:** https://hyeonhoyu.github.io/SoriNote/

## Features

- **Two audio sources**: microphone (room) and Chrome tab audio (online: Zoom on the web, Google Meet, YouTube). Turn on both for hybrid meetings.
- **Transcription and translation in one step**: audio is cut at each pause and sent to Gemini, which returns the exact transcript and translations together.
- **Several translation languages at once**: one main language plus up to three more (18 languages), for classes with students who speak different languages.
- **Speaker labels**: Gemini compares voices against reference clips of known speakers, so labels stay consistent through the meeting. Rename or merge speakers anytime.
- **Live meeting notes**: summary, topics, decisions, action items, arguments and counterpoints, names and terms. Every item links back to the lines it came from.
- **Fix the record**: click a line to replay its audio, edit a line (it is re-translated), fix a misheard word everywhere at once with undo, keep a vocabulary list.
- **Big captions** for projecting in a classroom, **file import** for recordings and videos, **export** to Markdown, SRT and TXT, saved records in the browser.
- **Interface in 5 languages**: 한국어, English, Español, 日本語, 中文.

## Start

1. Get a free Gemini API key at [Google AI Studio](https://aistudio.google.com/apikey).
2. Open the app in desktop Chrome or Edge, go to **Settings**, paste the key and press **Check key**.
3. Press **Mic (Room)** or **Tab audio (Online)**. For tab audio, turn on "Also share tab audio" in the share dialog.

## Privacy

There is no server. Your key, records and audio clips stay in your browser (localStorage and IndexedDB). Audio and text are sent only to Google Gemini under your own key.

## Limits

- A web page cannot capture the Zoom desktop app or speak into a meeting; use Zoom in the browser and share that tab.
- On phones only the microphone is available.
- Speaker labels are AI estimates; rename or merge them when they are wrong.

## Credits

Inspired by the design of [Cicada](https://github.com/wquguru/cicada) by wquguru (Apache-2.0). SoriNote is an independent web implementation and contains no Cicada code.

Made by Hyeonho Henry Yu, Ph.D. · [Buy me a coffee](https://buymeacoffee.com/henryyu)
