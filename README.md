<div align="center">

<img src="cassette.svg" alt="A blue vantachile audio cassette with turning reels" width="100%">

# VANTACHILE AND COLLECTION OF TAPES

**A shelf of cassette tapes in your browser: 409 songs, 163 artists, one HTML file.**

![Tracks](https://img.shields.io/badge/tracks-409-1F3FB0?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML%20%2B%20CSS%20%2B%20JS-no%20build-4a74ff?style=for-the-badge)
[![Telegram](https://img.shields.io/badge/Telegram-2456e6?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/vantachile)

[Features](#features) · [Getting started](#getting-started) · [Controls](#controls) · [Collection](#collection) · [Customization](#customization) · [Troubleshooting](#troubleshooting) · [Contact](#contact)

</div>

---

## About

**vantachile** is a music shelf inspired by the cassette era. Tracks stand in a row as 3D tapes, each with a spine, side faces and a cover sealed in glossy film. Pick a tape, press **Play**, and it comes alive: a mini cassette rises above the case, the reels spin and the loose tape in the background moves faster.

The whole player lives in a single file. It needs no server, installation, API keys or build step.

## Features

### 3D tapes
- Cases with all their faces, tilting as you move the cursor.
- One universal coating on every cover: gloss, case hinge, film creases, sealed edges and a golden tear strip.
- Entry animation, plus floating and rocking for the tape that is playing.

### Covers and music
- Real album covers from **Deezer**, with **iTunes** as a fallback.
- Tapes on screen load first, then the rest of the collection.
- Covers are remembered in your browser and appear instantly on your next visit.
- Until a cover loads, the tape shows a handwritten label with the artist's name.
- 30-second track previews and a link to the song's full page.
- If a recording is not found, a YouTube search button appears.

### Your own MP3s
- The **My MP3s** button adds audio files from your device.
- If a file name contains the title of a listed song, the file is attached to that tape and plays in full.
- All other files go to the **My files** shelf.
- For your own files, the equalizer shows the real sound spectrum.
- Files are never uploaded anywhere. Add them again after reloading the page.

### Comfort
- Search by title or artist in the **All tracks** list.
- Automatically moves on to the next track.
- Works on phones and desktops.
- Respects the system's reduced motion setting.

## Getting started

### The easiest way
1. Download `vantachile-playlist.html`.
2. Open it in **Chrome** or another modern browser.
3. Pick a tape and press **Play**.

You need an internet connection for covers, previews and fonts. Your own MP3s play without it.

### Local server (optional)
```bash
python3 -m http.server 8000
```
Then open `http://localhost:8000/vantachile-playlist.html`.

### Publishing with GitHub Pages
1. Create a repository and upload all the project files.
2. Rename `vantachile-playlist.html` to `index.html`.
3. Open **Settings → Pages**, choose **Deploy from a branch**, then the `main` branch and the `/ (root)` folder.
4. In a few minutes GitHub will show your site's address.

## Controls

| Action | Mouse or touch | Keyboard |
|---|---|---|
| Browse tapes | Drag, scroll wheel, **Back** / **Next** | `←` `→` |
| Select a tape | Click a neighboring tape | |
| Play a track | Click the center tape or **Play** | |
| Pause and resume | **❚❚** / **▶** button at the bottom | |
| Open the track list | **All tracks** | |
| Add your own files | **My MP3s** | |
| Message the author | **Telegram** link at the top | |

## Collection

| Shelf | What is on it | Tracks |
|---|---|---:|
| **2010–2012** | Hits from the start of the decade | 35 |
| **2013–2015** | The mid 2010s | 40 |
| **2016–2019** | The end of the decade | 33 |
| **More pop** | Even more pop | 110 |
| **Dance floor** | Dance music | 66 |
| **Hip-hop & R&B** | Hip-hop and R&B | 53 |
| **Indie & rock** | Indie and rock | 72 |
| **All** | The whole collection | **409** |

Featured artists include Lady Gaga, Taylor Swift, The Weeknd, Ariana Grande, Ed Sheeran, Bruno Mars, Avicii, Calvin Harris, Drake, Imagine Dragons, Coldplay, Arctic Monkeys, Lana Del Rey and many more.

## Customization

### Add a song
Find the `DATA` object in the file. Each line is one artist, and songs are separated by `|`:

```js
const DATA = {
'Indie & rock':`Coldplay:Paradise|A Sky Full of Stars
Lauv:I Like Me Better`
};
```

- A new line adds an artist.
- A new key in `DATA` creates a new shelf, and its tab appears automatically.
- Artist names must not contain `:`, and song titles must not contain `|`.

The track counter on the page updates itself. The number on the `cassette.svg` banner has to be changed by hand.

### Change the colors

| What | Where | Value |
|---|---|---|
| Background | `--paper` | `#08112e` |
| Text | `--ink` | `#e4ebff` |
| Accent | `--blue` | `#4a74ff` |
| Tape colors | `COL` array | seven shades of blue |
| Tape size | `--H` | `min(40vh,58vw)` |

Change `--paper`, `--ink`, `--blue` and `--H` in the second `:root` block, because it overrides the first one.

## How it works

```text
.
├── vantachile-playlist.html   the player: markup, styles, code and song list
├── cassette.svg               animated banner
└── README.md                  project description
```

| Task | Technology |
|---|---|
| 3D tapes and coating | CSS 3D transforms and gradients |
| Cover and preview search | Deezer API and iTunes Search API via JSONP |
| Sound and spectrum | `Audio` and the Web Audio API |
| Equalizer and background tape | Canvas 2D |
| Cover cache | `localStorage`, key `vc-covers` |
| Fonts | Inter Tight, Source Serif 4, Caveat |

## Troubleshooting

| What you see | What to do |
|---|---|
| Name labels instead of covers | Download the file, open it in Chrome and wait. Embedded previews often block Deezer and iTunes |
| `Music is blocked here` | Open the downloaded file in a regular browser and check your connection |
| `Recording not found` | Press **Search on YouTube** or add your own MP3 |
| `Press ❚❚ to start` | The browser blocked autoplay, so press the button at the bottom |
| Your file was not matched to a song | Include the track title in the file name, ideally with the artist |
| A cover is outdated | Clear the site data in your browser and the covers will load again |

## Privacy and rights

- The player requires no sign-up and contains no trackers or analytics.
- It connects to Deezer, Apple (iTunes) and Google Fonts.
- Music and cover art belong to their respective owners. The project stores no recordings and only plays the previews these services provide.

## Contact

<div align="center">

Ideas, bugs, or songs missing from the shelf:

### [Telegram](https://t.me/vantachile)

**vantachile**

</div>
