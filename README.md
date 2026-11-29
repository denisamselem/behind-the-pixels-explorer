# Behind the Pixels — Game Technology Explorer

> Behind every pixel lies a world of computer science and engineering.

**Behind the Pixels** is a small educational project. It gives a glimpse of the computer science and engineering hidden behind a modern 3D game, using an illustrative scene and a catalogue of 33 concepts.

The goal is simply to spark curiosity and give a few starting points for exploring further.

## Features

- **◉ Explore scene**: an illustrative fantasy game scene (hero, ruins, waterfall, vegetation, enemy) with annotated hotspots. Click one to see the technique behind it.
- **▦ Technology catalogue**: browse all 33 concepts, each with a short explanation and teaching pseudocode.
- **◴ Performance lab**: experiment with the frame budget. At 60 FPS a game has about 16.67 ms to produce each frame. See how the workload adds up, and how dependencies and synchronization decide whether overlapping work actually helps.
- **▷ Guided tour**: a step-by-step walkthrough of the main ideas.
- **EN / FR**: the interface is available in English and French.

## Getting started

There's nothing to install or build. The whole explorer is a single self-contained HTML file, with its styles, scripts and image embedded.

```bash
git clone https://github.com/denisamselem/behind-the-pixels-explorer.git
cd behind-the-pixels-explorer
open behind-the-pixels-explorer.html   # macOS; or just double-click the file
```

It works offline in any modern browser.

## Disclaimer

This is not a reference work.

- The explanations are deliberately simplified. The list of topics is far from exhaustive, and some descriptions may be imprecise or incomplete.
- The scene is an AI-generated illustration and doesn't come from a real game. The concepts describe common real-time game-engine techniques, not how any specific title works.
- The pseudocode and the performance lab are teaching models, not engine code or real measurements.

## Contributing

Corrections, suggestions and new concept ideas are welcome. Please open an issue or a pull request.

## License

This project uses two licences, one for the code and one for the educational content:

- **Code** (the HTML structure, CSS and JavaScript that make the explorer work) is released under the [MIT License](LICENSE).
- **Content** (the concept explanations, pseudocode, guided-tour text and translations) is released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE-CONTENT).
- **Scene image**: the illustrative game scene was generated with AI. It is shared under CC BY 4.0 to the extent any rights exist in it; AI-generated images may not be protected by copyright in some jurisdictions. It doesn't depict any real game.

You're free to reuse, adapt and share both, including in your own courses, as long as you credit the original:

> *Behind the Pixels* by Denis Amselem — https://github.com/denisamselem/behind-the-pixels-explorer — CC BY 4.0
