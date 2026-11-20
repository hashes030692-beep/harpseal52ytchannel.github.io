# harpseal52ytchannel.github.io

Official website for the [@harpseal52](https://www.youtube.com/@harpseal52) YouTube channel: funny baby harp seal clips, gaming videos, and a place to suggest new videos.

**Live site:** https://hashes030692-beep.github.io/harpseal52ytchannel.github.io/ *(enable GitHub Pages to publish)*

## Features

- **Get a Ticket:** Generates a random 10-digit ticket password (using the browser's secure random generator) with one-click copy.
- **Suggest a Video:** Submit a video idea with your ticket password.
- **Baby Harp Seal Club:** Enter a valid 10-digit ticket to join.
- **Hot Videos:** Links to featured videos on YouTube.
- **Responsive design:** Dark theme that works on desktop and mobile.

## Project Structure

```
.
├── index.html   # The entire site: HTML, CSS, and JavaScript in one file
├── LICENSE      # MIT License
└── README.md
```

The site is a single static page with no build step and no dependencies.

## Getting Started

### Run locally

No installation needed. Clone the repo and open the page:

```bash
git clone https://github.com/hashes030692-beep/harpseal52ytchannel.github.io.git
cd harpseal52ytchannel.github.io
open index.html      # macOS
# or: xdg-open index.html  (Linux)
# or: start index.html     (Windows)
```

### Deploy with GitHub Pages

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.

## Notes

- The ticket and club features run entirely in the browser. Nothing is stored or sent to a server, so suggestions are shown as confirmations only.
- The hero image is loaded from an external URL.

## Credits

Channel by [@harpseal52](https://www.youtube.com/@harpseal52) (formerly @sealplays52).

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
