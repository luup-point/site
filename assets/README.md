# Media files (what each file is, where it shows, how to replace it)

Every file the page references lives in this folder and is linked by path. Nothing is loaded from another site except the Mapbox attribution baked into the map screenshot.

## How to replace any file
1. Export the new file at the size in the table and keep the **same file name and folder**. Overwrite the old file. No code change is needed.
2. If the content changes (a different festival, different people), update that image's alt text in the three languages: the `T` object near the bottom of `index.html`, keys `pt`, `es`, `en`. The alt keys are listed in the table.
3. Keep the weights down: images under about 150 KB each, the video under about 500 KB. Use WebP at quality 80 for screenshots, JPEG at quality 82 for photos.
4. Browsers and GitHub Pages cache for roughly 10 minutes, so a replaced file can take that long to show up.
5. Keep the original, full-quality exports somewhere safe (a shared drive). Only the compressed files live in this repo.

## The files

| File (under `assets/`) | What it is | Where it shows | Spec now | Alt text key | Status |
|---|---|---|---|---|---|
| `video/hero.mp4` | Hero loop | Hero, right column on desktop, below the text on mobile | 1080×1350, H.264, yuv420p, 4.8 s, 33 fps, no audio, 216 KB | `heroAlt` (aria-label) | Placeholder-grade: the short character loop. The final hero video is still to come |
| `video/hero-poster.jpg` | Still shown before the video plays, with no JavaScript, and when reduced motion is on | Same slot | 1080×1350 JPEG, 62 KB. **Must be the first frame of `hero.mp4`** | `heroAlt` | Matches the current video |
| `img/app-map.webp` | Phone screenshot, festival map | Q&A row 1 | 900×1955 WebP, 102 KB | `r1alt` | Real app screenshot, Portuguese UI |
| `img/app-lineup.webp` | Phone screenshot, line-up | Q&A row 2 | 900×1955 WebP, 65 KB | `r2alt` | Real app screenshot, Portuguese UI |
| `img/app-news.webp` | Phone screenshot, news feed | Q&A row 3 | 900×1955 WebP, 119 KB | `r3alt` | Real app screenshot, Portuguese copy |
| `img/founders.jpg` | Founders photo | Black close, next to the About text | 800×800 JPEG, 23 KB. Shown at 132 px, so any square from 400 px up works | `photoAlt` | **PLACEHOLDER: a grey "FOUNDERS PHOTO" silhouette** |
| `img/luup-logo.png` | Wordmark with the character, white (#f9f9f7) on transparent | Header and footer, 40 px tall (36 px on mobile) | 1379×453 PNG, 30 KB | alt is the fixed text "LUUP." | Final |
| `img/moonwalk.svg` | Animated walking character (CSS animation inside the SVG) | Walks along the lime line at the top of the black close, only when reduced motion is off | viewBox 547×563, 56 KB | decorative, empty alt | Final |
| `img/favicon.svg` | Browser tab icon | `<head>` | 512 viewBox, 11 KB. Lime rounded square, black character | n/a | Final |
| `img/favicon.ico` | Fallback tab icon | `<head>` | 48×48, 5 KB | n/a | Final |
| `img/apple-touch-icon.png` | iPhone home-screen icon | `<head>` | 180×180 PNG, 5 KB | n/a | Final |
| `img/og-image.jpg` | Link preview card (WhatsApp, LinkedIn, iMessage, Slack) | `og:image` and `twitter:image`, absolute URL `https://luuppoint.com/assets/img/og-image.jpg` | 1200×630 JPEG, 32 KB. Wordmark plus the line "Feeling lost is optional." | n/a | Final design, **English line only** |
| `fonts/archivo-latin-400/600/800-normal.woff2` | Archivo, the brand font (not images) | Whole page | 14 KB each, Latin subset (covers PT and ES accents) | n/a | Final |

One piece of artwork is not a file: the small character perched on the lime line above the black close is an inline SVG in `index.html` (class `perch`). It is the same drawing as `favicon.svg`. If the character is ever redrawn, update `favicon.svg`, that inline SVG, `moonwalk.svg`, and re-export `luup-logo.png`, `og-image.jpg`, `apple-touch-icon.png` and `favicon.ico`.

## How each image is cropped (so the replacement fits)
- **Hero:** the 4:5 video is shown as a square, centred 64% of the way down, so only the band from about y = 173 to y = 1253 (of 1350) is visible, full width. Keep the subject inside that band.
- **Phones:** shown in a frame slightly taller than 9:16, cropped from the top. The bottom 20% of each screenshot is hidden (it is the app's tab bar). Keep what matters in the top 80%.
- **Founders photo:** centre-cropped to a square. A portrait or landscape photo works; keep faces near the middle.

## Replacement recipes (any machine with ffmpeg and cwebp)
- Hero video: `ffmpeg -i source.mov -vf "scale=1080:1350,fps=30" -an -c:v libx264 -profile:v high -pix_fmt yuv420p -crf 26 -movflags +faststart hero.mp4`
- Poster from its first frame: `ffmpeg -i hero.mp4 -frames:v 1 -q:v 3 hero-poster.jpg`
- Screenshot: `cwebp -q 80 -resize 900 0 screenshot.png -o app-map.webp`
