# CIRCRAFT

**Block-by-block building tool**

Circraft is a browser-based planner for circular block builds. Design layouts, build upward in layers, preview your island in isometric view, and calculate material quantities.

<img src="assets/poster.png" alt="Circraft promotional poster" width="340">

## Features

- Circular grids from 3 to 101 blocks in diameter
- Custom palettes with up to 10 colors
- Paint, flood-fill, reset and empty-space tools
- Add, duplicate, rename and remove build layers
- Isometric preview of stacked layers
- Per-color material counts and island specifications
- Standalone circle row calculator with selectable rows
- Import and export layouts as text or JSON

## Getting started

Open `index.html` in a modern browser. No dependency installation, compilation or server is required. All application logic runs in the browser. The interface loads pixel fonts from Google Fonts when available and uses local fallback fonts otherwise.

## Repository structure

```text
.
├── index.html       # Application (HTML, CSS and JavaScript)
├── favicon.png      # Browser icon
├── favicon.ico      # Multi-size browser icon
├── assets/
│   └── poster.png   # Promotional artwork
├── .nojekyll        # Plain static GitHub Pages publishing
├── .gitignore
└── README.md
```

## Deploy with Cloudflare Pages

1. Push this repository to GitHub.
2. In Cloudflare Workers & Pages, create a Pages project, connect GitHub, and select the repository.
3. Configure the project:

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Framework preset | None |
| Build command | `exit 0` |
| Build output directory | `.` |
| Root directory | Leave blank |

4. Deploy. Subsequent pushes to the production branch trigger new deployments.

See [Cloudflare Pages static HTML documentation](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/).

## Optional: GitHub Pages

In the GitHub repository, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

See [GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Technology

Vanilla HTML, CSS and JavaScript, with Canvas for isometric rendering. No framework or backend.
