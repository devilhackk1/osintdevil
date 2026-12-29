# Ꭰᴇᴠɪʟ Hᴀʀᴅ Bᴏᴍʙᴇʀ

Telegram bot — Call / SMS / WhatsApp / Mix / Bulk Mix API runner.
Reply-keyboard-only UI, switchable button themes, 100% free mode (no coins, no redeem keys, no referral system).

## Features

- **100+ APIs** for Call / SMS / WhatsApp / Mix / Bulk Mix
- **Zero inline keyboards** — everything runs on reply keyboards (Main Deck, Live Control Deck, Mode Select, Theme Picker, Admin Deck, Channel Verify)
- **Theme engine** — 4 switchable themes (`Cyber Hard`, `Emerald Matrix`, `Crimson Overdrive`, `Ocean Prime`) via the 🎨 Theme button
- **Small Caps text style** across menus, alerts, dashboards and buttons
- **Live typing-style messages**
- **Concurrent workers** — `MAX_WORKERS = 25`, `SMS_MAX_WORKERS = 40`
- **Built-in health server** on `$PORT` (default `10000`) for hosting platforms

## Requirements

- Python 3.9+
- `pyTelegramBotAPI>=4.16.0`
- `requests>=2.31.0`

## Configuration

The bot reads its token from the `BOT_TOKEN` environment variable.

```bash
export BOT_TOKEN="123456789:AA_your_token_here"
```

For local runs you can instead create a `config_token.py` (git-ignored):

```python
TOKEN = "123456789:AA_your_token_here"
```

`.env.example` is included as a template.

> Keep your real token out of git — `.env` and `config_token.py` are already ignored.

## Run locally

```bash
pip install -r requirements.txt
export BOT_TOKEN="your-token"
python main.py
```

## Deploy on Render (Web Service)

1. Push this repo to GitHub.
2. On Render: **New → Web Service** and pick the repo.
3. **Build command:** `pip install -r requirements.txt`
4. **Start command:** `python main.py`
5. Add environment variable `BOT_TOKEN` = your Telegram bot token.
6. The built-in HTTP server binds to Render's `PORT` (default `10000`) for health checks — no extra port setup needed.

`Procfile` is included (`web: python main.py`) for platforms that read it.

## Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Or with the GitHub CLI: `gh repo create <repo-name> --public --source=. --push`

## Project structure

```
main.py            # bot source
requirements.txt   # dependencies
Procfile           # process definition for hosting platforms
.env.example       # env template
.gitignore         # keeps secrets and caches out of git
```
