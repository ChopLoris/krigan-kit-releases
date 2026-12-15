# Krigan Kit

**Krigan Kit** is an all-in-one desktop studio built for **Roblox creators & developers** — streamlining Audio & Animation uploading, real-time audio mastering, Asset Cloning, DataStore Migration, and direct Roblox Studio integration in a sleek monochrome desktop interface.

> **Note:** This repository hosts official release installers and signed auto-update manifests only.


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/3ee209bd-827d-461e-84af-86495abc45eb" />


---

## ✨ Key Features

### 🎵 Single Upload — Audio Preview Studio
- **URL & Local File Support:** Load audio from YouTube/SoundCloud URLs or local files (`.mp3`, `.ogg`, `.wav`, `.flac`, `.m4a`, `.aac`, `.opus`).
- **5-Band Parametric Equalizer:** Real-time `60Hz`, `250Hz`, `1kHz`, `4kHz`, and `12kHz` (`-12 dB` to `+12 dB`) with presets (*Flat, Bass Boost, Vocal Clear, Bright, Warm*).
- **Live Web Audio Preview:** Hear your Speed & Equalizer adjustments live before uploading.
- **Roblox Normal Speed Calculator:** Automatically calculates `Sound.PlaybackSpeed = 1 / speed` so pitch-shifted audio plays back at normal speed in Roblox Studio.
- **Auto-Split (> 350s) & Custom Part Editor:** Automatically splits long audio (> 350s after speed) into Roblox-compliant parts, with customizable Start/End seconds and per-part preview.

### 🚀 Batch Upload Studio
- **Input List (Batch):** Paste multiple URLs or import `.txt` lists for parallel processing.
- **Channel Scraper:** Scrape and auto-upload tracks from YouTube channels or playlists.
- **Multi-File Local Audio & Animation `.rbxm`:** Batch upload local audio files or Roblox `.rbxm` / `.rbxmx` animations.
- **Shared Folder Sync:** Automatically scan and upload local audio & animation folders.
- **Isolated Multi-Task Workspace:** Track multiple concurrent tasks with individual progress bars, real-time logs, `.lua` / `.csv` export, and per-task Asset Permissions sharing.

### ⧉ Asset Cloner (Audio & Animation)
- Supports **Asset ID List** (automatic name & type detection from Roblox metadata) and **JSON Format** (flat & nested categories).
- Strictly filters for **Audio** & **Animation** assets.
- Clone & re-upload directly via **Roblox Open Cloud API** or download locally.

### ⛁ DataStore Migration (Open Cloud v2)
- Migrate **Standard DataStore** (Global & Custom Scope) and **Ordered DataStore** between Roblox Experiences.
- Select directly from saved Open Cloud accounts.
- Built-in **Skip Existing** (anti-duplicate), **Skip Empty**, automatic null-stripping, and rate-limit retry handling.

### ◉ Monitor, Studio Bridge & Permissions
- **Moderation Watcher:** Tracks `PENDING`, `APPROVED`, and `REJECTED` statuses automatically (with startup auto-recheck).
- **Studio Bridge:** Automatically pushes approved Audio & Animation IDs directly into Roblox Studio.
- **Bulk & Per-Task Asset Permissions:** Grant Group or Experience access in batches of 50 via Open Cloud.

### 🌍 Bilingual & User-Friendly
- **English & Bahasa Indonesia** support with first-launch language picker and instant `EN / ID` toggle.
- Built-in **Full Guidelines** handbook with step-by-step tutorials for every feature.
- **Automatic Signed Updates:** Receive new features & fixes automatically inside the app.

---

## 📦 Download & Installation

1. Go to the [**Latest Release**](https://github.com/ChopLoris/krigan-kit-releases/releases/latest) page.
2. Download **`Krigan Kit_<version>_x64-setup.exe`**.
3. Run the installer and launch **Krigan Kit** (all media dependencies are bundled — no external setup required).
4. Activate your **Krigan Kit License Key** and add your **Roblox Open Cloud API Key** in the **Accounts** tab.

### System Requirements
- **OS:** Windows 10 / Windows 11 (64-bit)
- **Account:** Valid Krigan Kit License Key & Roblox Open Cloud API Key

---

## 💬 Community, Support & Updates

Join our official Discord server for update announcements, guides, and support:

👉 **https://discord.gg/q6GzBxgv2f**
