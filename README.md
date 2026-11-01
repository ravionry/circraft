# Circraft

**A block-by-block circle builder and calculator for Minecraft Skyblock.**

Circraft is a browser-based tool designed to make building circular islands in Minecraft Skyblock easier. It helps plan circular layouts, visualize block placement, manage multiple building layers, and calculate the number of blocks needed for each row.

This is a **personal-use hobby project**, created through vibe coding and AI-assisted development to make planning and building circle-shaped Skyblock islands less tedious.

## Features

### Builder
- **Circular Grid:** Create circular layouts with diameters ranging from 3 to 101 blocks.
- **Color Palette:** Start with Green, Brown, and White, with room for up to 7 additional custom colors.
- **Custom Colors:** Choose colors using HEX codes, a color picker, or preset colors.
- **Painting Tools:** Paint individual blocks, flood-fill connected areas, reset colors, or create empty spaces.
- **Multiple Layers:** Add, duplicate, rename, remove, and edit independent building layers.
- **Isometric Preview:** View your stacked layers in a 3D-style island mockup.
- **Material Summary:** Track block counts, color distribution, and empty spaces.

### Circle Calculator
A standalone calculator that works independently of the Builder.

- Calculate the number of blocks in each row of a circle.
- Supports diameters from 3 to 101 blocks.
- Select individual rows using checkboxes.
- View selected block totals and the overall circle total.
- Select all rows or clear the selection.

### Import & Export
- Export layouts as JSON files.
- Copy layouts as JSON.
- Import previously saved JSON layouts.
- Import legacy TXT layouts.
- Paste layout data directly into the application.

## Getting Started

Circraft is a static web application. No installation, backend, or build process is required.

### Run Locally

1. Download or clone this repository.
2. Open `index.html` in your browser.
3. Start planning your island!

### Deploy with GitHub Pages

1. Fork or clone this repository.
2. Make sure the main HTML file is named `index.html`.
3. Open your repository's **Settings**.
4. Navigate to **Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select your deployment branch (usually `main`) and the `/ (root)` folder.
7. Save and wait for GitHub Pages to publish your site.

Your Circraft instance will be available at:

`https://ravionry.github.io/circraft/`

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- HTML Canvas API
- Google Fonts (Press Start 2P and Silkscreen)

No frameworks, package managers, or build tools are required.

## Data & Privacy

- Layouts are handled locally in your browser.
- There is no application backend or account system.
- Your designs stay in your browser unless you export or copy them.
- Exported layouts can be saved and imported later.

**Note:** Circraft does not currently implement automatic cloud saving or cross-device synchronization.

## Development Note

Circraft was **vibe-coded** with AI assistance through iterative prompting, experimentation, and manual adjustments.

It was created primarily to make designing and building circular islands in Minecraft Skyblock easier and more convenient.

This is a personal hobby project, not a commercial product. Features and implementation may change as development continues. Bugs and unexpected behavior are possible.

## Usage Disclaimer

**Circraft is intended for personal use only.**

It was made as a personal tool for planning Minecraft Skyblock circle islands. It is not intended for commercial use, redistribution, or resale without permission from the project owner.

Minecraft is a trademark of Mojang Studios. Circraft is an unofficial, fan-made tool and is not affiliated with, endorsed by, or sponsored by Mojang Studios or Microsoft.

---

*Made for personal Skyblock projects and builders who think in blocks.*
