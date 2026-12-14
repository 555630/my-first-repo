# E-commerce Product Image Prompt Generator

A free, open-source tool for cross-border e-commerce designers (TEMU / Amazon sellers) that turns one product description into a complete, copy-ready set of **10 commercial product-image prompts** — plus a 15-second product ad-video prompt.

No API key, no install, no build step. Open `index.html` in any browser.

## Why

AI image generators produce inconsistent product shots when prompts are improvised one by one: the product changes shape, color drifts, and every image looks like the same template. This tool enforces a structured workflow:

1. **Understand the product first** — structure, color, material, texture, selling points, target buyers, use scenarios.
2. **Plan 10 distinct images** — each with a different creative theme, composition, scene, angle, and lighting. No repetitive formulas.
3. **Lock product consistency** — every prompt carries strict constraints: never change the product's shape, proportions, color, structure, logo, or details; never invent parameters or functions.

## Features

- 🖼️ **10-image set planner** — hero shot, lifestyle scene, detail close-up, size comparison, flat lay, in-use shot, packaging, feature callouts, seasonal scene, and brand story image.
- 🎬 **15-second ad-video prompt** — shot list, camera movement, and pacing decided from the product's features; cinematic, physically plausible motion, consistent product appearance.
- 📐 **800×800 by default** — clean, simple, international commercial style with clear English on-image text, tuned for TEMU / Amazon listings.
- 📋 **One-click copy** — copy a single prompt or the whole set as Markdown.
- 🌏 **Bilingual UI** — English / 中文.

## Usage

1. Open `index.html` (or serve the folder with any static server).
2. Describe your product: name, category, color, material, key selling points, target buyers.
3. Click **Generate** and copy the prompts into your image generator of choice, together with your reference product photo.

## Prompt principles

The full prompt system is documented in [`prompts.md`](prompts.md):

- Product consistency is non-negotiable — shape, proportions, color, logo, and details stay identical to the reference photo.
- Never invent specs, parameters, or functions the product does not have.
- Each of the 10 images must differ in theme, composition, scene, angle, and lighting.
- Realistic commercial photography look: real light and shadow, no filter, no yellow cast, no AI plastic feel.

## Roadmap

- [ ] Batch generation queue (plan 10, generate one by one)
- [ ] TEMU / Amazon style presets
- [ ] Multi-language on-image text
- [ ] Export prompt sets as JSON for automation pipelines

## License

MIT — free to use, modify, and share.
