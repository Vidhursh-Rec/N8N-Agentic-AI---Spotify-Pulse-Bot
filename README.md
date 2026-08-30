<div align="center">

# 🎵 PulseBot — Agentic Entertainment Intelligence System

### *An autonomous three-tier n8n workflow that curates music by mood and hunts down concerts before you do*

[![n8n](https://img.shields.io/badge/Orchestration-n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![Groq](https://img.shields.io/badge/LLM-Groq%20Llama%203.3-F55036?style=for-the-badge)](https://groq.com)
[![Spotify](https://img.shields.io/badge/API-Spotify-1DB954?style=for-the-badge&logo=spotify&logoColor=white)](https://developer.spotify.com)
[![Telegram](https://img.shields.io/badge/Delivery-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots)

---

> **"Spotify tells you what you listened to last year.**
> **PulseBot tells you what to listen to right now — based on how you actually feel."**

---

</div>

## 📌 What is this?

An agentic automation system built on **n8n**, orchestrating Spotify, Groq LLM, and Telegram into a single autonomous pipeline that solves two everyday frictions: **repetitive playlists** and **fragmented concert discovery**.

No app to open. No dashboard to check. Everything arrives as a Telegram message — at the exact moment it matters.

---

## 🧠 Three-Tier Architecture

| Tier | Trigger | What It Does |
|---|---|---|
| 🎧 **Tier 1 — Weekly Refresh** | Monday, 9 AM | Pulls last 6 days of listening history, excludes repeats, generates a fresh playlist via Spotify Recommendations API |
| 😤 **Tier 2 — MoodSync** | Daily, 7 PM | Sends a mood prompt via Telegram buttons → Groq maps mood to audio features (energy, valence, tempo) → playlist generated in 3–5 seconds |
| 🎤 **Tier 3 — Concert Alert** | Daily, 9 AM | Monitors followed artists, cross-references real-time web search (Tavily), filters stale events by current date, sends verified booking links |

---

## ✨ Features

### 🔁 Zero-Repetition Playlist Engine
Excludes the last 6 days of played tracks before generating recommendations — no more hearing the same song on Monday and Tuesday's commute.

### 🎯 Real-Time Mood Mapping
Tap one button — *Stressed / Tired / Neutral / Good / Pumped* — and Groq LLM translates it into Spotify audio-feature targets, generating a matching playlist on the spot.

### 🎫 Verified Concert Alerts
Not a static scrape — every alert is date-filtered against *today's* date to eliminate the stale, months-old "concert" results that plague simple keyword searches.

### 📊 Unified Analytics Layer
Every mood, playlist, and concert event logs to Google Sheets — feeding a 30-day pattern report and a live Looker Studio dashboard, functioning like a **daily Spotify Wrapped**.

---

## 🔬 Key Engineering Challenges Solved

- **Groq TPM rate limits** — solved via batched artist processing (`Limit` node) + `Wait` delays between LLM calls
- **Telegram MarkdownV2 parse errors** — special characters (`#`, `-`, `.`) breaking message delivery, resolved by switching parse modes and sanitizing text templates
- **OAuth redirect mismatches** — Spotify's 2025 security update deprecated `localhost` redirect URIs; migrated to explicit `127.0.0.1` loopback addressing
- **Stale search results** — Tavily returning past-dated events; fixed with a dynamic `Date & Time` node injecting the current date directly into every search query

---

## 🛠️ Tech Stack

```
Orchestration   →  n8n (self-hosted, Community Edition)
LLM Inference   →  Groq API (Llama 3.3 70B)
Music Data      →  Spotify Web API (recommendations, followed artists, recently played)
Web Search      →  Tavily API (real-time concert discovery)
Notifications   →  Telegram Bot API
Data Storage    →  Google Sheets (mood_logs · concert_alerts · playlist_history)
Analytics       →  Google Looker Studio
```

**Total infrastructure cost: ₹0** — every component runs on a free tier.

---

## 📂 Repository Structure

```
pulsebot/
├── workflows/
│   ├── tier1_weekly_playlist.json
│   ├── tier2_moodsync.json
│   ├── tier3_concert_alert.json
│   └── spotify_backup.json
├── docs/
│   ├── architecture_diagram.png
│   └── PulseBot_Project_Document.docx
└── README.md
```

---

## 🚀 Run Locally

```bash
npm install -g n8n
$env:N8N_EDITOR_BASE_URL="http://127.0.0.1:5678"
n8n start
```

Open `http://127.0.0.1:5678` → import workflows from `/workflows` → connect your own Spotify, Groq, Telegram, and Google Sheets credentials.

---

## 🎯 Status

| Workflow | Status |
|---|---|
| Weekly Playlist Refresh | ✅ Live |
| Spotify Discover Weekly Backup | ✅ Live |
| Concert Alert System | ✅ Live |
| MoodSync (Mood-Based Playlist) | 🟡 In Progress — webhook/HTTPS deployment pending |
| Monthly Wrap Dashboard | ⬜ Planned |

---

## 🏛️ Built By

**Vidhursh Kumar V** · B.Tech AI & Data Science · Rajalakshmi Engineering College
*Final Year Project — Agentic AI Systems*

---

<div align="center">

**If this helped you — drop a ⭐ on the repo**

</div>
