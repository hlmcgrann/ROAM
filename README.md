# Roam M-1 — Landing Page

A single-page marketing site for the Roam M-1 cooler. Everything is self-contained in `index.html` — all CSS lives in an inline `<style>` block and all JavaScript (including a bundled copy of [Lenis](https://github.com/darkroomengineering/lenis) for smooth scrolling) is inline. No build step, no dependencies to install.

## Required media assets

`index.html` loads four files by name from the repo root. **You must add these yourself** — they aren't included here. Filenames must match exactly:

| File | Format | Used for |
|------|--------|----------|
| `roam-m1-hero.webp` | WebP image | Hero product shot + scroll-scrub image |
| `cooler-360-poster.webp` | WebP image | Poster frame shown before the 360° video plays |
| `cooler-360.mp4` | MP4 video | The 360° product spin |
| `night-waves.mp3` | MP3 audio | Ambient background track |

Drop them in next to `index.html`. The page still loads without them, but those sections will show broken media.

## Final structure

```
roam-m1/
├── index.html
├── roam-m1-hero.webp        ← you add
├── cooler-360-poster.webp   ← you add
├── cooler-360.mp4           ← you add
├── night-waves.mp3          ← you add
├── .nojekyll
├── .gitignore
└── README.md
```

## Push to GitHub

```bash
cd roam-m1
git init
git add .
git commit -m "Initial commit: Roam M-1 landing page"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Deploy on GitHub Pages

1. In the repo, go to **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Set the branch to `main` and the folder to `/ (root)`, then **Save**.
4. Your site will be live at `https://<your-username>.github.io/<your-repo>/` within a minute or two.

The included `.nojekyll` file tells GitHub Pages to serve everything as-is rather than running it through Jekyll.
