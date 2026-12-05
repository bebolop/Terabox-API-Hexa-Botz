# 🚀 Hexa Bot — Free TeraBox Downloader Bot (Powered by Hexa Store API)

> ⚡ **Powerful • Fast (`aria2c`) • Reliable • Ready-to-Deploy**

A production-ready **Telegram TeraBox Downloader Bot** built with **Pyrogram / Kurigram**, **`aria2c`**, and **FFmpeg**, powered by the **[Hexa Store](https://t.me/Hexa_StoreBot) Free TeraBox API** and created by **[Hexa Botz](https://t.me/Hexa_Botz)**.

Send any TeraBox share link → fetch file metadata via **Hexa API** → download at high speed with **`aria2c`** → upload straight to Telegram..


---

## 🔥 Get Free TeraBox API — Hexa Store

This bot is powered by **[Hexa Store (@Hexa_StoreBot)](https://t.me/Hexa_StoreBot)**.
Anyone can use this template out of the box, or integrate the **Hexa Store TeraBox API** into your own bots and apps:

- 🤖 **Get Free API / Bot:** [@Hexa_StoreBot](https://t.me/Hexa_StoreBot)
- 🤖 **Live Test Bot:** [@Hexa_TeraBot](https://t.me/Hexa_TeraBot)
- 🌐 **API Endpoint:** `https://hexastore.apps.mistral.run/v1/extract`
- 🔑 **Free API Key (included in `.env.example`):** `hx_free_LQifbY0i3QbUPo_K4aMzgIFBKVncj_-f`
- 📦 **Get your own / upgrade key:** Message **[@Hexa_StoreBot](https://t.me/Hexa_StoreBot)** or join **[Hexa Botz](https://t.me/Hexa_Botz)**

### Example API Usage

```python
import requests

API_KEY = "hx_free_LQifbY0i3QbUPo_K4aMzgIFBKVncj_-f"
ENDPOINT = "https://hexastore.apps.mistral.run/v1/extract"

resp = requests.post(
    ENDPOINT,
    headers={"X-API-Key": API_KEY, "Content-Type": "application/json"},
    json={"url": "https://terabox.com/s/1ExampleLink"},
    timeout=30,
)
data = resp.json()
if data.get("ok"):
    f = data["files"][0]
    print(f["name"], f["size_formatted"])
    print("Download:", f["download_link"])
```

---

## ✨ Features at a Glance

- ⚡ **Hexa Store API** — fast, clean `POST /v1/extract` resolution with `download_link`
- 🚀 **`aria2c` Multi-Connection Downloader** — up to 16 parallel connections (`--split`, `--continue=true`) with live progress, speed & ETA
- 🎬 **FFmpeg Auto-Remux & Split** — remuxes `.mkv`/`.ts`/`.avi`/`.webm` to playable `.mp4` without re-encoding and splits files > 2 GB automatically
- 🔎 **Smart TeraBox Link Detection** — supports `terabox.com`, `1024terabox.com`, `terafileshare.com`, `teraboxapp.com`, `4funbox.com`, `mirrobox.com`, and 40+ mirrors
- 📁 **Folder & Multi-File Support** — paginated file list with **Download All** batch mode
- 🖼️ **Smart Thumbnails** — sharp FFmpeg video frame previews + custom `/set_thumb` support
- ⚡ **Instant File Cache** — optional `CACHE_CHANNEL_ID` for instant resends on repeat requests
- ♻️ **Auto-Resume** — resumes interrupted `aria2c` downloads after a bot restart
- 💎 **Premium Plans, Referrals & Force-Sub** — daily limits, UPI/QR payment flow, referral rewards, and admin controls
- 💾 **JSON + Optional MongoDB** — works with zero database setup or scales with MongoDB
- 🐳 **Docker-Ready** — `Dockerfile` includes Python 3.12, `aria2`, and `ffmpeg`

---

## 🛠️ Installation & Setup

### 1️⃣ Configure Environment

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Fill in the required Telegram credentials:

```env
API_ID=
API_HASH=
BOT_TOKEN=
OWNER_ID=
```

Hexa API is pre-configured (you can override it anytime in `.env`):

```env
HEXA_API_KEY=hx_free_LQifbY0i3QbUPo_K4aMzgIFBKVncj_-f
HEXA_ENDPOINT=https://hexastore.apps.mistral.run/v1/extract
```

Optional settings:

```env
ADMINS=
LOG_CHANNEL=
CACHE_CHANNEL_ID=
MONGO_URI=
PARALLEL_CONNECTIONS=8
SPLIT_LARGE=1
DAILY_LIMIT=3
```

### 2️⃣ Install Dependencies

Make sure `aria2c` and `ffmpeg` are installed on your system:

```bash
# Ubuntu / Debian
sudo apt-get update && sudo apt-get install -y aria2 ffmpeg

# Python packages
pip install -r requirements.txt
```

### 3️⃣ Start the Bot

```bash
python bot.py
```

---

## 🐳 Deployment (Koyeb, Render, Docker & VPS)

### ☁️ Deploy on Koyeb (Recommended)

1. Push/fork this repository to your GitHub.
2. Create a new **Web Service** on [Koyeb](https://app.koyeb.com/).
3. Choose **Docker** as the builder (uses the included `Dockerfile` with Python 3.12 + `aria2` + `ffmpeg`).
4. Set the exposed port to `10000` (or let Koyeb inject `PORT` automatically — the bot binds `0.0.0.0:$PORT`).
5. Set the health check path to `/health` (or `/`).
6. Add your environment variables (`API_ID`, `API_HASH`, `BOT_TOKEN`, `OWNER_ID`, etc.) and deploy!

### 🐳 Docker Deployment

```bash
docker build -t hexa-bot .
docker run -d --name hexa-bot -p 10000:10000 --env-file .env hexa-bot
```

---

## 🔎 Supported TeraBox Links

`terabox.com` • `teraboxapp.com` • `1024terabox.com` • `terafileshare.com` • `teraboxshare.com` • `4funbox.com` • `mirrobox.com` • `nephobox.com` • `momerybox.com` • `tibibox.com` • `dubox.com` • and other `tera*` share links (`?surl=` and `/s/` paths are normalized automatically).

---

## 🤖 Bot Commands

### User Commands
- `/start` — Welcome menu & status
- `/help` — How to use the bot
- `/about` — Bot & developer info
- `/cancel` — Cancel active downloads
- `/plans` — View premium plans
- `/mystatus` — Check daily limit & plan status
- `/referral` — Invite friends & earn rewards
- `/settings` — Custom caption, thumbnail & dump chat

### Admin Commands
- `/stats` — Bot usage statistics
- `/users` — Total user count
- `/broadcast` — Broadcast a message to all users
- `/ban` / `/unban` — Ban or unban a user
- `/addpremium` / `/removepremium` / `/premiumlist` — Manage premium users
- `/clearcache` — Clear cached file entries

---

## 📂 Project Structure

```text
.
├── bot.py              # Main Telegram bot, aria2c downloader & FFmpeg pipeline
├── terabox_api.py      # Hexa Store API (/v1/extract) client & link normalizer
├── stream_proxy.py     # aiohttp /health endpoint & keep-alive web server
├── store.py            # JSON + optional MongoDB persistence
├── requirements.txt    # Python dependencies
├── Dockerfile          # Production Docker image (Python 3.12 + aria2 + FFmpeg)
├── Procfile            # Process file for PaaS deployments
├── .env.example        # Environment variables template
├── .dockerignore
├── .gitignore
└── README.md
```

---

## 👑 Credits & Branding

- 🌐 **Free TeraBox API:** [Hexa Store (@Hexa_StoreBot)](https://t.me/Hexa_StoreBot)
- 💬 **Telegram Channel:** [Hexa Botz](https://t.me/Hexa_Botz)
- ⚡ **Powered By:** Hexa Botz
