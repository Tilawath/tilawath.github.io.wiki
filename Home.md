# Al-Mushaf — Online Quran Audio Player

**Al-Mushaf** is a calm, distraction-free, editorial-style web application built purely for listening to the Holy Quran. Inspired by the classic **Mushaf Al-Madinah**, it pairs a clean minimalist layout with a frosted-glass audio player, live waveform visualization, and smooth navigation across all 114 Surahs.

---

## ✨ Key Features

* **Editorial Visual Design:** Features the classic Green Saudi Quran (Mushaf Al-Madinah) alongside a high-contrast, clutter-free interface.
* **Frosted-Glass Audio Player:**
  * Live vertical-bar waveform visualizer and interactive seek bar.
  * Tactile playback controls: **Previous**, **Play / Pause**, and **Next**.
  * **Smart Repeat Modes:** Cycle cleanly through `Off`, `Repeat 1x`, `Repeat 2x`, and `Unlimited (∞)`.
  * **Shuffle Play:** Randomize Surah playback with a single click.
* **Three-Dot (`⋮`) Options Menu:**
  * **Reciter Selection:** Switch seamlessly between renowned reciters without losing your current Surah. Defaults to **Saad Al Ghamdi**.
  * **Custom Accent Colors:** Personalize the player's accent color (Emerald Green, Royal Gold, Periwinkle Blue, Teal Slate, Terracotta, Deep Rose, or custom), automatically saved in your browser.
* **Glassmorphism Surah List:** All 114 Surahs housed in a dedicated, smooth-scrolling translucent container with quick search/filtering and an active equalizer indicator.
* **Responsive Layout:** Adapts cleanly across desktop monitors and mobile browsers.

---

## 🎧 Managing Reciters & Audio

### Default Built-In Reciters
Al-Mushaf streams high-quality Surah audio directly from reliable Quran CDN servers (such as `mp3quran.net`), keeping the repository lightweight and fast. **Saad Al Ghamdi** is pre-selected by default.

### Adding Custom Reciters (Static / GitHub Workflow)
1. Prepare a folder named after the reciter (e.g., `Abdul-Basit/`).
2. Name your MP3 files using padded Surah numbers (`001.mp3` through `114.mp3`).
3. Upload the folder to your audio host (e.g., Archive.org, Cloudflare R2, or directly in the repo for small sets).
4. Add the reciter's name and base audio URL to `reciters.json`:

```json
{
  "name": "Saad Al Ghamdi",
  "baseUrl": "[https://server7.mp3quran.net/s_gmd/](https://server7.mp3quran.net/s_gmd/)",
  "default": true
}