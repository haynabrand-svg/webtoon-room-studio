# Webtoon Room Studio

A local-first creative studio for building vertical animated scenes for a faceless lifestyle account.

## Current prototype

- Import a room photo as the background.
- Import a WEBTOON character image (transparent PNG recommended).
- Adjust character scale and placement with sliders or drag the character directly in the preview.
- Choose reusable scene presets: Morning reset, Study with me, Rainy afternoon, and Late night thoughts.
- Apply daylight, golden-hour, evening, or rainy color moods.
- Add subtle camera movement, floating petals, and edge-only rain effects.
- Environmental effects are drawn behind the character to keep the face unobstructed.
- Add a short caption.
- Export a still scene as PNG.
- Preview and record a vertical 9:16 WebM video in the browser.

## Run locally

Open `index.html` in a modern browser (Chrome or Edge recommended). No build step or server is required.

## Publish with GitHub Pages

A GitHub Actions workflow is included at `.github/workflows/pages.yml`. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**. Pushes to `main` will then trigger deployment. The live URL appears in the workflow run summary.

## Privacy

Images are loaded from the user's device into the browser using local object URLs. The prototype does not upload images or send them to a server. The assets are not committed to this repository.

## Character design rule

Keep the character's face fully visible. Do not place text, props, decorative overlays, or interface elements over the face. Use a transparent character PNG for the cleanest compositing.

## Roadmap

1. Add reusable character pose/expression sets and character presets.
2. Add a storyboard and content planner for Reels, TikTok, and Pinterest.
3. Add more precise layer controls and face-safe effect zones.
4. Improve export options and add MP4 conversion guidance.
