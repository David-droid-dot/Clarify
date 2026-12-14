# Clarify

Clarify is an accessibility web app combining text-to-speech, live speech-to-text captions, and Braille text conversion to make written and spoken information more accessible to people with visual and hearing impairments.

> **Sound becomes words. Words become sound.**

## Features

- **Text-to-speech:** Read entered text aloud with adjustable voice settings, including speed, pitch, and volume where supported by the browser.
- **Live captions:** Use browser speech recognition to transcribe speech into on-screen text.
- **Transcript tools:** Review, copy, clear, and download recognized text.
- **Braille text conversion:** Convert entered text into Unicode Braille and dot-number representations.

## Getting started

1. Download or clone this repository.
2. Open `clarify.html` in a supported web browser.
3. Allow microphone access if you want to use live speech recognition.

No account or installation is required for the basic browser-based experience.

## Browser support and privacy

Clarify uses browser-provided speech features. Text-to-speech availability and voices depend on the device and browser. Live speech recognition requires browser support and microphone permission; depending on the browser, audio may be processed by a browser or platform speech service rather than entirely on the device. Check your browser's settings and privacy documentation before using live captions with sensitive conversations.

## Project status

Clarify is an independent prototype. Its features and accessibility behavior should be tested with people who use assistive technologies before relying on it in important situations. Braille output is a text conversion feature; this project does not claim direct integration with refreshable Braille hardware.

## Built with

- HTML
- CSS
- JavaScript
- Browser speech APIs

## Feedback

Suggestions, bug reports, and accessibility feedback are welcome through GitHub Issues.
