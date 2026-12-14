# Changelog

## v1.1

### Added
- Added a media transcription workflow for selected audio and video files.
- Added file selection and drag-and-drop support for audio/video media.
- Added a URL field to load supported media links in an embedded player.
- Added transcription controls for starting, pausing, resuming, and stopping recognition during playback.
- Added transcript copy and download actions for the generated media transcript.
- Added status and error messaging for unsupported file types, missing speech-recognition support, and media-link limitations.

### How it works
- Media is played in the browser while the browser's speech-recognition API is used to recognize spoken content.
- The file workflow attempts to route playable media audio into the recognition session using browser media-stream/audio-context capabilities where available.
- Link playback is dependent on the hosting platform's embed and audio-access policies. Some services, including YouTube in many browser contexts, do not expose their audio stream to the page, so link transcription is not guaranteed.

### Notes
- Recognition availability and accuracy depend on browser support, device capabilities, audio quality, and the speech service used by the browser.
- This release does not add a server-side transcription backend or guarantee transcription from every video URL.
