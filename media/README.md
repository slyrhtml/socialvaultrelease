# Screenshot sources

The screenshots show SocialVault's existing HTML/CSS/JavaScript renderer, captured locally in Chrome with sample data. They are not generated illustrations or redesigned screens.

- Renderer source: `slyrhtml/socialvaultapp`, commit `70380c42ab92466e80b4fd8aea27da6e4fdf71fe`.
- Views: `dashboard.html`, `download-history.html`, `agent.html`, and `upscaler.html`.
- Capture size: 1440 × 960 CSS pixels, at 1.5 device scale.
- The account, credits, file names, platform labels, tags, and history are example data. No real account is signed in and no source-platform downloads are performed.
- Authentication and plan responses are local fixtures. Remote account services, model downloads, background artwork, presence, update prompts, and notifications are not contacted during capture.
- The logo is the existing SocialVault website asset. The renderer's animated logo is disabled for capture.
- The editor contains an actual sample video loaded through its import function. The upscaler shows its live preview before an export; the image is not a measured AI enhancement result.
- Screenshots are exported as WebP and stripped of embedded metadata. The logo and source image fixtures are cleaned as well. Decoded pixels are compared before and after cleanup.

## Sample media

The image and video fixtures come from MDN's CC0 sample media directories:

- [Flower video](https://github.com/mdn/interactive-examples/blob/main/live-examples/media/cc0-videos/flower.mp4). The flower thumbnail is a frame extracted at two seconds.
- [Elephant image](https://github.com/mdn/interactive-examples/blob/main/live-examples/media/cc0-images/elephant-660-480.jpg).
- [Gecko image](https://github.com/mdn/interactive-examples/blob/main/live-examples/media/cc0-images/gecko-320-213.jpg).
- [Grapefruit image](https://github.com/mdn/interactive-examples/blob/main/live-examples/media/cc0-images/grapefruit-slice-332-332.jpg).
- [Painted hand image](https://github.com/mdn/interactive-examples/blob/main/live-examples/media/cc0-images/painted-hand-298-332.jpg).
- [Surfer image](https://github.com/mdn/interactive-examples/blob/main/live-examples/media/cc0-images/surfer-240-200.jpg).

The platform labels in the example library demonstrate interface states; they do not claim these files were downloaded from those platforms.

## Reproducing the captures

The application repository keeps the capture script at `scripts/capture-release-screenshots.cjs`. Run it from that repository's root on a Mac with Google Chrome, Node.js 22+, and the project's Sharp dependency installed. It uses an isolated browser profile and a server bound to localhost, then closes both.

It expects the following local fixtures:

| File in `/private/tmp/` | Source |
| --- | --- |
| `socialvault-tailwind.js` | `https://cdn.tailwindcss.com`, the compiler used by the app |
| `socialvault-demo.mp4` | MDN `cc0-videos/flower.mp4` |
| `socialvault-flower.jpg` | Frame at two seconds from the flower video |
| `socialvault-elephant.jpg` | MDN `cc0-images/elephant-660-480.jpg` |
| `socialvault-gecko.jpg` | MDN `cc0-images/gecko-320-213.jpg` |
| `socialvault-grapefruit.jpg` | MDN `cc0-images/grapefruit-slice-332-332.jpg` |
| `socialvault-painted-hand.jpg` | MDN `cc0-images/painted-hand-298-332.jpg` |
| `socialvault-surfer.jpg` | MDN `cc0-images/surfer-240-200.jpg` |

Source files are served from `https://interactive-examples.mdn.mozilla.net/media/` under the paths listed above. Clean the source images before capture and the exported screenshots afterward with the user's image metadata cleaner.

The script writes `download.webp`, `vault.webp`, `quick-edit.webp`, and `upscaler.webp` into `docs/release-media/`. Publish that directory's images and this document to `media/` in the release repository, and publish `docs/RELEASE_README.md` as its root README.
