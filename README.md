# NTune Training Website

Static website for NTune Training (Dallas, TX) — Coach Zach Lewis.
Plain HTML, CSS, and JavaScript. No build step, no dependencies.

## Project structure

```
index.html          All page content (sections, text, links)
css/styles.css      All styling (brand colors are CSS variables at the top)
js/main.js          Scroll animations, FAQ accordion, video category filter
images/
  ntune-logo.png    Nav logo (transparent background)
  favicon.png       Browser tab icon
  photos/           Put coach, athlete, and training photos here
.nojekyll           Tells GitHub Pages to serve files as-is
```

## Publish with GitHub Pages (auto-updates on every commit)

1. Create a new GitHub repo and upload all of these files (keep the folder structure).
2. Repo **Settings → Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch **main**, Folder **/ (root)**, then Save.
4. After a minute the site is live at `https://<username>.github.io/<repo-name>/`.
5. From then on, every change committed to `main` updates the live site automatically.

Custom domain: Settings → Pages → Custom domain, then point the domain's DNS to GitHub Pages.

## Brand

Colors live at the top of `css/styles.css`:

| Variable | Hex |
|---|---|
| `--crimson` | `#C0182A` |
| `--gold` | `#E8A800` |
| `--black` | `#0a0a0a` |

Fonts: Barlow Condensed (headings), Inter (body), Roboto Mono (labels) via Google Fonts.

## Placeholders to replace

Search `index.html` for these:

| What | Where to look |
|---|---|
| Booking link | `calendly.com` and `calendar.google.com` in the `#booking` section |
| Instagram / TikTok / Facebook links | `instagram.com`, `tiktok.com`, `facebook.com` in the `#social` section |
| Coach photo | "Photo of Coach Lewis" in the `#about` section |
| Athlete names, stats, quotes | `#success`, `#transformations`, `#spotlight`, `#testimonials` |
| Videos | `#videos` section (the `video-card` blocks) |
| Prices | Not shown on the site yet |

Only use real athlete names, photos, and stats with permission (parents' permission for minors).

## Adding photos

1. Put the original files in `images/photos/`.
2. Resize for web first: about 1600px wide for large images, saved as JPG (quality ~80) or WebP. Originals straight from a camera or SD card are fine to start from, but they are too big to upload as-is.
3. Reference them in `index.html`, for example:
   `<img src="images/photos/coach-zach.jpg" alt="Coach Zach Lewis training an athlete" loading="lazy">`

Do not send photos through text or messaging apps. They get compressed and look blurry. Use an SD card, AirDrop, or Google Drive.

## Adding videos

Don't store video files in the repo (GitHub has file size limits and they slow the site down). Upload to YouTube as **Unlisted**, then embed in a `video-card`:

```html
<iframe src="https://www.youtube.com/embed/VIDEO_ID" title="Video title"
  allowfullscreen loading="lazy"></iframe>
```

## Optional: Athlete Spotlight

The Athlete Spotlight section is wrapped in `<!-- SPOTLIGHT START -->` and `<!-- SPOTLIGHT END -->` comments. Delete everything between them to remove it.

## Local preview

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.
