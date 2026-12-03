# 🎧 Audio Verse — Music Discovery Web App

![Audio Verse Desktop Preview](images/preview-desktop.jpg)

🔗 **Live Demo:** [Try Audio Verse Live](https://audio-verses.netlify.app/)

---

## 💡 Why I Built This

Audio Verse is not built to replace mainstream streaming platforms like Spotify or YouTube. It started from a personal frustration:
1. Mainstream recommendation algorithms often loop popular tracks, making **niche and hidden gem songs** harder to uncover.
2. Standard automated previews often miss the emotional highlight of a song—sometimes the best moment is in the *intro*, *guitar solo*, or *outro*.

**Audio Verse v0.1** serves as the UI/UX and audio-player foundation: a fast, distraction-free music discovery interface built with Vanilla JavaScript before evolving into a community-driven curation platform.

---

## ✨ Current Features (v0.1)

* 🎛️ **Custom Global Audio Player:** Sticky bottom music player with drag-and-touch progress timeline, *Shuffle*, *Repeat*, and volume control.
* 🎚️ **Mood Explorer & Auto-Load Feed:** Instant discovery by mood (*Relax, Upbeat, Sad, Jazz, Workout*) plus curated initial tracks loaded automatically on startup.
* 📻 **Genre-Based Auto Radio:** Automatically searches for similar-genre tracks when the current playlist finishes.
* 💾 **Local Persistence (`localStorage`):** Saves favorite tracks and up to 5 unique recent search keywords locally in the browser.
* 📱 **Mobile-First Bottom Navigation & PWA:** Responsive layout that adapts the desktop sidebar into a mobile bottom navigation bar, complete with `manifest.json` and lockscreen controls via the **Media Session API**.
* ⌨️ **Keyboard Shortcuts:** `Space` (Play/Pause), `Left/Right Arrow` (Seek ±5s), and `M` (Mute/Unmute).

---

## 📱 Mobile View

<img src="images/preview-mobile.jpg" width="280" alt="Audio Verse Mobile View" />

---

## 🛠️ Tech Stack

* **HTML5** (Semantic Layout & Audio Element)
* **CSS3** (Flexbox, CSS Grid, Media Queries, Keyframe Animations)
* **Vanilla JavaScript (ES6+)** (Fetch API, Async/Await, DOM Manipulation, LocalStorage, Media Session API)
* **API:** Apple iTunes Search API

---

## 🧠 Technical Challenges & Solutions

1. **Preventing Overlapping Audio:** Centralized playback into a single `<audio>` element instead of creating separate audio players per card.
2. **Handling API Pagination Limits:** Implemented client-side pagination using `Array.slice()` (12 tracks per page) on top of iTunes Search API results.
3. **Responsive Navigation Without Duplicating HTML:** Transformed the desktop `<aside class="sidebar">` directly into a mobile bottom navigation bar using CSS `@media` queries.

---

## 🚀 Next Roadmap

* [ ] Activate the **Explore** tab with human-curated *hidden gem* cards, short stories, and highlight timestamps.
* [ ] Integrate official embed players for full-track playback.
* [ ] Add user accounts and cloud database support so listeners can follow each other and share curated boards.