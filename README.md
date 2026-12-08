# Bongo Coach

A rhythm practice coach for a two-cavity bongo cajón. It's one HTML file, with no server, no account and no tracking. Audio is analysed on your device and never uploaded.

**Open it:** https://danielca90.github.io/bongo-coach/ (once GitHub Pages is on, see below)

## What it does
- **Practice:** pick one of 14 preloaded rhythms (or your own), set the BPM and press Start. After a count-in, you play along with the click. The app hears every hit, labels it **L** (low cavity), **H** (high cavity) or **S** (slap), lines your take up with the target, and scores it:
  - notes hit, missed and extra;
  - timing in ms, early or late, per note;
  - tone accuracy;
  - steadiness and tempo drift;
  - plus coaching tips.
- **Free play:** just play. It shows your tempo (BPM), how steady you are, your timing spread and how many tones of each kind, live.
- **Rhythms:** edit or create patterns, hear them, import them as text, or turn a recording into a rhythm.
- **Setup:** teach it your drum's three tones (recommended), measure your phone's audio latency, and adjust sensitivity.

## Use it on an iPhone
1. Open the link in **Safari**, then tap Share → **Add to Home Screen**.
2. Allow the microphone when asked. Prop the phone 0.5–1 m from the drum.
3. Go to **Setup → Teach my tones**: play about 6 of each tone.
4. Then **Setup → Latency** (with headphones off, the speaker-loopback test), or tap along.
5. Go to Practice, pick a rhythm and play.

Headphones with a cable give the cleanest click timing. Bluetooth headphones add a delay that the latency step corrects.

## Turning on GitHub Pages
This repository was created **private**, and Pages on a private repository needs a paid GitHub plan. To publish it for free:

1. Settings → General → Danger Zone → Change visibility → **Public**.
2. Settings → **Pages** → Source: *Deploy from a branch* → `main` / `(root)` → Save.

The app is at the link above about a minute later.

Source, tests and the design journal live in the `away-sesion/bongo-coach/` folder of the Chalete- repository, on branch `claude/bongo-rhythm-comparison-0w8im6`. This `index.html` is the build output (`node build.mjs`).
