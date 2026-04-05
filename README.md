# Project Title

ISATMA Musical Dial Controller — What It Does
This is a browser-based musical instrument that lets you play notes and chords by hovering over a circular dial, and sends the results as MIDI signals to your DAW or synthesizer.
quadripegia

---

## Features

The Dial
The main circle is divided into two types of clickable targets arranged in a ring:
Green circles trigger a single note. Hover over one and it plays; move away and it stops.
Cyan hexagons trigger a full chord (three notes at once — a triad). Same hover-to-play behavior.
The notes that appear depend on which scale (Major, Minor, Dorian, etc.) and root note (C, D, G, etc.) you've selected in the header dropdowns. The root note always sits at the 12 o'clock position.

The Outer Ring (Key Presets)
The thin ring around the outside is divided into 6 wedge-shaped segments. Each one is a preset combination of root + scale. Hovering a wedge previews it in the sidebar; clicking applies it instantly and rebuilds the whole dial.

MIDI Output
The app uses your browser's Web MIDI API to send real MIDI signals out. You pick a virtual MIDI port from the dropdown (e.g. loopMIDI on Windows, IAC on Mac) and it routes the notes straight into any DAW or software synth listening on that port.

The Breath Switch
This is a hands-free control. It uses your microphone and listens specifically for low-frequency breath/blow energy (filtered below 30Hz). When you blow past the threshold, it automatically cycles to the next preset on the dial — like turning a page with a puff of air. You can tune the sensitivity (Gain), trigger level (Threshold), and how long it waits before it can retrigger (Hold ms).

The Sidebar
Interface Guide — quick reference for what each shape does.
Preset Readout — shows a preview when you hover the outer ring.
MIDI Monitor — a live scrolling log of every note on/off event with timestamps.


## Demo (Optional)
Describe how it works or add a link.

---

## Installation

Step-by-step instructions:

1. Download or clone the repo:
   git clone https://github.com/yourusername/your-repo.git

2. OUse this with a virtual MIDI cable and play into a digital audio workstation
---

## Controls (if relevant)

- Mouse over = action
- Microphone input = action
- Keyboard = action
- They could have a built in web camera but we're using a 3rd party web camera that's free called Facenav.org

---

## Technology Used

- JavaScript
- HTML
- MIDI / Web Audio API

---

## Contributing

Explain if others can help.

---

## License

MIT License (or whatever you choose)

---

## Author

Your name
