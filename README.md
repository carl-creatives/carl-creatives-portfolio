# Carl Creatives — portfolio website

Static site, no build step. Open `index.html` in a browser, or publish the folder with GitHub Pages
(`_build` is excluded by `.gitignore`).

```
index.html                 home page: showreel, category menu + mosaic gallery, client cards
clients/*.html             one page per client (edits grouped by category, newest first, header video)
assets/portfolio.js        THE LIST OF EVERY VIDEO - gallery and client pages are built from it
assets/video/showreel.mp4  the motion-graphics showreel (1:40, 1080p)
assets/video/*.mp4         the few edits that are not on Google Drive (Shofs Reels, Musikschule, ...)
assets/preview/*.mp4       5-second silent hover previews (~100 KB each)
assets/hero/*.mp4          looping header clips for the client pages
assets/img/*.jpg           posters / thumbnails
assets/client.css|js       shared styles + script for client pages
_build/                    scripts that regenerate the reel, previews and web clips (not published)
```

## Where the videos play from
To keep the GitHub repository small, most videos stream from **Google Drive** (`gd:` in portfolio.js)
or **YouTube** (`yt:`). Only the showreel, previews, header loops and a handful of clips live in the repo.

**Google Drive files only play for visitors if they are shared as "Anyone with the link — Viewer".**
Easiest: share the whole *Editing Portfolio* folder that way once; every file inside inherits it.

## Adding a video
1. Upload it to the Editing Portfolio folder on Drive, open it, and copy the id from the link
   (`drive.google.com/file/d/<THIS PART>/view`). For YouTube, copy the `v=` id.
2. Add one entry to `assets/portfolio.js`: `id`, `client`, `cats` (`ads`, `organic`, `youtube`, `podcast`,
   `interview`), `fmt` (`v` 9:16, `h` 16:9, `s` 1:1), `year`, and `gd: '<id>'` or `yt: '<id>'`.
   It then shows up in the home-page gallery and on the client page (newest year first) automatically.

## Gallery order
"All work" and "Ad Creatives" use the staggered mosaic. Starred (`star: true`) and newest items come first,
and the list takes turns between clients (or brands, for ads) so no single client fills the top.

## Client page headers
Set on each page's `<main>` tag: `data-hero-gd` (Drive id), `data-hero-yt` (YouTube id) or `data-hero-src` (a local loop).
The Shofs use "1M Seeds" from Drive; Ryze uses the "How we scaled clients to $200K/month" YouTube video.

## Showreel
`_build\build-showreel.ps1` renders it; the edit itself (timings, clips, titles) is in `_build\reel\Reel.cs`.
Every move sits on the beat grid of "Funk" (Aurec, 108 BPM). Preview frames: `.\build-showreel.ps1 -Stills "5,20,40"`.
It warns when any title or card would leave the screen before it has finished animating in.

## Before publishing
- Share the Drive folder as "Anyone with the link" (see above).
- Check the licence of the music track (Aurec – Funk).
