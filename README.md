# Harpseal52 Official Channel Hub

The official static website for [@harpseal52](https://www.youtube.com/@harpseal52), formerly known as **sealplays52**.

**Live site:** https://hashes030692-beep.github.io/harpseal52ytchannel.github.io/

## About the site

The hub introduces the Harpseal52 channel and its characters, including Yuzetuwong and Project Red-Eye. It contains channel information and direct links to featured YouTube videos.

Harpseal52 produces family-friendly AI-made funny, learning, cartoon, horror, and entertainment content.

## Features

- Responsive layout for desktop and mobile
- Light and dark theme support based on the visitor's system preference
- Section navigation using simple button-style links
- Direct links to the YouTube channel and featured videos
- Yuzetuwong, desert, Project Red-Eye, channel information, and links sections
- No sign-up, account system, server, or browser database
- No build step or package dependencies

## Project structure

```text
.
├── index.html                          # Main GitHub Pages page
├── Harpseal52 Official Channel Hub.html # Full HTML export
├── LICENSE                             # MIT License
└── README.md
```

Both HTML files contain the site in a single document. `index.html` is the page GitHub Pages serves by default.

## Run locally

No installation is required:

```bash
git clone https://github.com/hashes030692-beep/harpseal52ytchannel.github.io.git
cd harpseal52ytchannel.github.io
open index.html
```

On Linux, use `xdg-open index.html`; on Windows, use `start index.html`. You can also serve the folder with any static server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Update the site

Edit `index.html` to change text, links, sections, or styles. The HTML, CSS, and page markup are kept together in that file.

## Deploy with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the `main` branch and the `/ (root)` folder.
4. Save the settings and wait for GitHub Pages to publish the site.

## Credits

Channel and characters: [@harpseal52](https://www.youtube.com/@harpseal52).

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
