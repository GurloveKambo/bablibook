# Jastaj & Babli — Storybook PWA

A no-text, tap-through picture book for a two-year-old. Jastaj (cartoon) and Babli are the main characters across 20 pages: waking up, brushing, breakfast, 12 animals with real sounds, Punjabi rhyme pages (fish, peacock, parrot, dhol/bhangra), balloons, shapes, counting stars, tools, vehicles, music, garden, bath, and bedtime.

- Tap the **right side** for the next page, **left side** for the previous page. Swipe and arrow keys also work.
- Tap the pictures in the middle for sounds and animations.
- Works on iPhone and tablet, portrait or landscape. Installable and works offline after the first visit.
- No real photos of Jastaj are included — he is a cartoon character.

## Host on GitHub Pages (free)

1. On github.com, create a new **public** repository, e.g. `jastaj-babli-storybook`.
2. Unzip the download, then upload **the contents of the folder** (not the folder itself) to the repository: `index.html`, `manifest.webmanifest`, `sw.js`, `assets/`, `icons/`, `README.md`, `ANIMAL-CREDITS.md`.
   - Easiest: on the empty repo page click **uploading an existing file**, drag everything in, then **Commit changes**.
3. In the repo go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. Wait a minute or two. Your book will be at:
   `https://YOUR-USERNAME.github.io/jastaj-babli-storybook/`

## Install on iPhone / iPad

1. Open the GitHub Pages link in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Open it from the home-screen icon — it runs fullscreen and works offline.

On Android/tablet Chrome: open the link, tap **⋮ → Install app / Add to Home screen**.

## Notes

- Sound starts after the first tap (browser rule).
- If you update files later, bump the cache name in `sw.js` (e.g. `jastaj-babli-v2`) so devices fetch the new version.
- Animal photo/sound sources and licences: see `ANIMAL-CREDITS.md`.
