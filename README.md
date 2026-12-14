# Clarify

Clarify is an accessibility web app combining text-to-speech, live speech-to-text captions, and Braille text conversion to make written and spoken information more accessible to people with visual and hearing impairments.

> **Sound becomes words. Words become sound.**

## Features

- **Text-to-speech:** Read entered text aloud with adjustable voice settings, including speed, pitch, and volume where supported by the browser.
- **Live captions:** Use browser speech recognition to transcribe speech into on-screen text.
- **Transcript tools:** Review, copy, clear, and download recognized text.
- **Braille text conversion:** Convert entered text into Unicode Braille and dot-number representations.
- **Recorded media transcription (v1.1):** Select an audio or video file, play it in the app, and use browser speech recognition to produce a transcript.
- **Media links (v1.1):** Paste a web address to load an embedded media player. Link playback and transcription support depend on the source site and browser; some platforms do not expose playable audio to the page.

## Getting started

1. Download or clone this repository.
2. Open `clarify-v1.1.html` for the latest version, or `clarify.html` for the original version.
3. Allow microphone access if prompted and supported when using speech recognition.

No account or installation is required for the basic browser-based experience.

## Browser support and privacy

Clarify uses browser-provided speech features. Text-to-speech availability and voices depend on the device and browser. Speech recognition requires browser support and may rely on a browser or platform speech service rather than entirely on-device processing. For media transcription, the browser must be able to play the selected file and provide audio to the speech-recognition feature. External video links are especially dependent on the hosting platform's embed and audio-access rules. Check your browser's settings and privacy documentation before using speech recognition with sensitive content.

## Project status and limitations

Clarify is an independent prototype. Its features and accessibility behavior should be tested with people who use assistive technologies before relying on it in important situations. Recognition quality varies with browser support, audio quality, accents, background noise, and the media source. Braille output is a text conversion feature; this project does not claim direct integration with refreshable Braille hardware.

## Built with

- HTML
- CSS
- JavaScript
- Browser speech APIs

## Versions

- **v1.0:** Core text-to-speech, live captions, transcript tools, and Braille text conversion.
- **v1.1:** Adds recorded audio/video file selection and transcription controls, plus a URL field and embedded media-player workflow.

## Feedback

Suggestions, bug reports, and accessibility feedback are welcome through GitHub Issues.
