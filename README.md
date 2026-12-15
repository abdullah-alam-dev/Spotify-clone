<div align="center">

<img src="docs/readme/hero-spotify.svg" alt="Spotify Clone — animated hero with pulsing play button, dancing equalizer and floating album cards" width="100%"/>

### Press play. The library builds itself.

**A Spotify-inspired music player in pure HTML, CSS and JavaScript — no framework, no backend, no build step.**
Drop songs into folders, and the app discovers the albums, covers and playlists on its own.

[![HTML5](https://img.shields.io/badge/HTML5-structure-E34F26?logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-responsive-1572B6?logo=css3&logoColor=white)](style.css)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)](script.js)
[![Framework](https://img.shields.io/badge/framework-none-1DB954)](#-how-it-works)
[![Albums](https://img.shields.io/badge/albums-10-1DB954)](#-the-library)
[![Songs](https://img.shields.io/badge/songs-28-1DB954)](#-the-library)

| 💿 10 albums | 🎵 28 songs | 🧩 0 frameworks | 📁 folder-driven | 📱 responsive |
|:---:|:---:|:---:|:---:|:---:|
| auto-discovered | loaded dynamically | vanilla everything | `info.json` + `cover.jpg` | hamburger menu |

[**▶ Your first 60 seconds**](#-your-first-60-seconds) · [**The library**](#-the-library) · [**Features**](#-features) · [**How it works**](#-how-it-works) · [**Quickstart**](#-quickstart) · [**Architecture**](#-architecture) · [**Limitations**](#-honest-limitations)

<img src="docs/readme/proof-strip.svg" alt="Verified stats: 10 albums, 28 songs, 0 frameworks, 3 CSS files, 280 lines of JavaScript, 100 percent folder-driven" width="100%"/>

</div>

---

## ▶ Your first 60 seconds

1. **Serve the folder** with a local server (see [Quickstart](#-quickstart)) and open the page — the sidebar, library and album grid appear, built entirely by JavaScript reading the `songs/` directory.
2. **Pick an album card** — *Angry Songs*, *Chiptune*, *Cinematic*, *No Copyright Songs*… the playlist fills itself with that folder's tracks, names cleaned up automatically.
3. **Hit play.** The seekbar starts tracking in real time, the song timer counts, and the play button becomes pause.
4. **Drag through the song** by clicking anywhere on the seekbar, skip with next/previous, ride the volume slider, or mute with one click.
5. **Shrink the window.** The layout folds into a mobile view with a hamburger menu — same player, smaller stage.

<img src="docs/readme/player-alive.svg" alt="Animated player bar: spinning vinyl, dancing equalizer, seekbar filling, volume slider moving" width="100%"/>

---

## 💿 The library

The library is not hard-coded. Every folder inside `songs/` is an album: drop in MP3s, a `cover.jpg`, and an `info.json` with a title and description — the app fetches the directory listing, reads each `info.json`, and renders the cards.

| Album | Folder | Songs |
|---|---|---:|
| Angry Songs | `songs/Angry songs/` | 2 |
| Chiptune Songs | `songs/Chiptune/` | 2 |
| Cinematic Songs | `songs/Cinematic/` | 2 |
| Dark Horse Songs | `songs/Dark Horse/` | 2 |
| Ethnic Songs | `songs/Ethnic/` | 2 |
| Steampunk Songs | `songs/Steampunk/` | 2 |
| Bright Songs | `songs/brightsongs/` | 3 |
| Copyright Songs | `songs/cs/` | 6 |
| Just Chill Songs | `songs/justchill/` | 2 |
| No Copyright Songs | `songs/ncs/` | 5 |
| **Total** | **10 albums** | **28 songs** |

Adding your own album is exactly as magical as it sounds: create a folder, add songs + `cover.jpg` + `info.json`, refresh. No code changes.

<img src="docs/readme/divider.svg" alt="Animated equalizer divider — play, seek, repeat" width="100%"/>

---

## ✨ Features

| Feature | What it does |
|---|---|
| ▶️ **Play / Pause** | One `Audio` element drives everything; the button toggles state and icon |
| ⏭️ **Next & Previous** | Steps through the current album's track list |
| 💿 **Dynamic albums** | Album cards generated from folders + `info.json` + `cover.jpg` |
| 🎶 **Dynamic playlist** | Clicking an album fetches and lists its songs instantly |
| 🎚️ **Live seekbar** | Real-time progress circle; click anywhere to jump |
| ⏱️ **Live song time** | Current time / total duration, formatted `mm:ss` |
| 🔊 **Volume + mute** | Slider control with one-click mute/unmute icon swap |
| 🧹 **Clean track names** | File names decoded and tidied for display automatically |
| 📱 **Responsive UI** | Desktop sidebar layout folds to mobile with hamburger menu |

---

## 🧠 How it works

```mermaid
flowchart LR
    A[Page loads] --> B[fetch songs/ directory listing]
    B --> C[For each folder: fetch info.json]
    C --> D[Render album cards<br/>cover + title + description]
    D --> E[User clicks an album]
    E --> F[fetch folder listing, filter .mp3]
    F --> G[Render playlist with clean names]
    G --> H[Click a song / press play]
    H --> I[Audio element plays]
    I --> J[timeupdate drives seekbar + timer]
    J --> K[Seek · volume · mute · next · previous]
```

The whole trick is delightfully old-school: the local server's directory listing *is* the API. `displayAlbums()` fetches `songs/`, parses the returned HTML for folder links, then reads each album's `info.json`. `getSongs()` does the same inside a folder, keeping only `.mp3` links. Playback, seeking, volume and track navigation are plain DOM + the browser's `Audio` API — 280 lines of JavaScript, zero dependencies.

---

## 🚀 Quickstart

> ⚠️ The app fetches directory listings with relative URLs, so it needs a local server that serves folder listings — opening `index.html` as a file won't load the library.

**Option A — VS Code Live Server (the intended setup)**

1. Clone the repo and open the folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` → **Open with Live Server** (it serves on port `5500` by default).
4. Press play. 🎧

**Option B — any static server with directory listings (any port)**

```bash
git clone https://github.com/abdullah-alam-dev/Spotify-clone.git
cd Spotify-clone
python -m http.server 5500   # then open http://127.0.0.1:5500
```

---

## 🏗 Architecture

| File | Role |
|---|---|
| `index.html` (189 lines) | Sidebar, library, album grid, playbar markup |
| `style.css` (324 lines) | Core layout, cards, playbar, seekbar |
| `utility.css` | Flex/spacing/rounded utility classes |
| `mediaqueries.css` (503 lines) | Responsive breakpoints + hamburger behaviour |
| `script.js` (280 lines) | Album discovery, playlist loading, playback engine |
| `songs/<album>/` | MP3s + `cover.jpg` + `info.json` per album |
| `logo.svg` · `home.svg` · `search.svg` · `playlist.svg` | UI icons (plus Font Awesome 6.5.2 via CDN) |

**Stack:** HTML5 · CSS3 · JavaScript (ES6) · Font Awesome · Browser Audio API. No framework, no bundler, no backend, no database.

---

## ⚖️ Honest limitations

- **Needs a directory-listing server:** fetch URLs are relative, so any port works, but album/song discovery relies on the server's folder listing. GitHub Pages serves no listings (and the MP3s are Git LFS objects), so it won't run there as-is.
- **Learning clone, not a product:** no accounts, no search backend, no streaming service — sign-up/log-in buttons are visual only.
- **Your songs, your responsibility:** playback depends on the MP3 files present in `songs/`; the repo's audio is stored via Git LFS pointers.
- **No automated tests and no license file** in the repo — it's a frontend learning project, presented honestly at that scale.
- **Not affiliated with Spotify.** Built to learn frontend development, audio handling and dynamic UI updates.

---

## 🗺 Roadmap

- [x] Relative fetch paths (any local port)
- [ ] A static `songs.json` manifest so it deploys without directory listings (GitHub Pages included)
- [ ] Shuffle + repeat modes
- [ ] Keyboard shortcuts (space, arrows)
- [ ] Recently-played / liked-songs persistence with `localStorage`

---

<div align="center">

### 🎵 Ten albums. Twenty-eight songs. Zero frameworks.

*Drop a folder in. Press play. The library builds itself.*

</div>
