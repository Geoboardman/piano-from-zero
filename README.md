# Piano from zero

A free beginner piano course that listens to a real keyboard, lights up the keys to press, and coaches wrong notes and hand position.

- 20 lessons, public-domain songs, a note trainer and a hand position check
- USB MIDI input in Chrome, Edge or Firefox on a computer, and Chrome on Android
- Microphone input for keyboards with no USB port
- Progress is saved in the browser; nothing is sent anywhere

Everything is in `index.html`, with no build step. Lessons are in `UNITS` and songs are in `SONGS`, written as `note:beats/finger`.

To run it locally: `npx serve .`
