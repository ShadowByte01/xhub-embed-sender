<div align="center">

<img src="https://img.shields.io/badge/xHub-Embed%20Sender-4da8ff?style=for-the-badge&logo=discord&logoColor=white" alt="xHub Embed Sender" />

# ⚡ xHub Embed Sender

**A premium, zero-dependency Discord Webhook & Embed builder — runs entirely in your browser.**

[![License: MIT](https://img.shields.io/badge/License-MIT-silver?style=flat-square)](LICENSE)
[![HTML](https://img.shields.io/badge/Built%20With-HTML%2FCSS%2FJS-4da8ff?style=flat-square&logo=html5&logoColor=white)](index.html)
[![No Dependencies](https://img.shields.io/badge/Dependencies-Zero-00e87a?style=flat-square)](#)
[![Discord Webhooks](https://img.shields.io/badge/Discord-Webhook%20API-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com/developers/docs/resources/webhook)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-black?style=flat-square&logo=github&logoColor=white)](#-deployment)

<br/>

> A sleek, fully client-side tool for crafting and sending Discord webhook messages — with full embed support, live preview, saved webhooks, JSON import/export, and a polished dark UI. No installs. No servers. No tracking. Just open and use.

<br/>

![xHub Preview](docs/preview.png)

</div>

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔗 **Webhook Manager** | Paste, validate, save, and load up to 12 Discord webhook URLs with localStorage persistence |
| 🤖 **Bot Identity** | Override the webhook's display name and avatar URL per-message |
| 💬 **Message Content** | Full markdown support — `**bold**`, `*italic*`, `` `code` ``, `~~strikethrough~~` |
| 🎨 **Embed Builder** | Complete Discord embed construction — color, author, title, description, fields, images, footer, timestamp |
| 🖼️ **Live Preview** | Real-time Discord-accurate message preview as you type — no page reload needed |
| 📋 **JSON Import / Export** | Save embed templates as `.json` files and reload them instantly |
| 🖥️ **Console Log** | Built-in log panel showing every action and HTTP response in real time |
| 📄 **JSON Viewer** | See the exact payload that will be sent to Discord before you send it |
| 🎭 **4 Themes** | Blue Steel · Teal Chrome · Deep Purple · Amber Forge — switch instantly |
| 🔒 **Zero Backend** | Runs 100% in your browser. Nothing is sent to any third-party server except Discord |

---

## 🚀 Quick Start

### Option 1 — Open Directly (Instant, No Setup)

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/xhub-embed-sender.git

# Open in your browser — no build step, no server needed
open xhub-embed-sender/index.html
```

> On Windows: double-click `index.html`  
> On macOS: `open index.html`  
> On Linux: `xdg-open index.html`

### Option 2 — GitHub Pages (Recommended for sharing)

See [Deployment](#-deployment) section below.

### Option 3 — Local Dev Server

```bash
# Python 3
python3 -m http.server 8080

# Node (npx)
npx serve .

# Then open: http://localhost:8080
```

---

## 📖 How To Use

### 1. Enter Your Webhook URL

Paste your Discord webhook URL into the **Connection** panel on the left.

```
https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN
```

> **How to get a webhook URL:**  
> Discord Server → Channel Settings → Integrations → Webhooks → New Webhook → Copy Webhook URL

Click **Save** to store it for future sessions (saved in your browser's localStorage).  
Click **Validate** to ping Discord and confirm the webhook is active.

---

### 2. Set Bot Identity *(optional)*

In the **Bot Identity** section, override:
- **Username** — the display name shown on the message
- **Avatar URL** — a direct link to any image (`.png`, `.jpg`, `.gif`)

---

### 3. Write Your Message

Use the **Message Content** field. Supports Discord markdown:

| Markdown | Result |
|---|---|
| `**text**` | **Bold** |
| `*text*` | *Italic* |
| `` `text` `` | `Inline code` |
| `~~text~~` | ~~Strikethrough~~ |
| `__text__` | Underline |

---

### 4. Build Your Embed

Toggle **Enable Embed** in the right panel, then fill in:

- **Accent Color** — hex color picker synced to a text input
- **Author** — name, optional URL, optional icon image
- **Title** — clickable if a Title URL is provided
- **Description** — markdown supported
- **Fields** — up to 25 fields, each togglable as inline or block
- **Images** — large embed image + small thumbnail
- **Footer** — text, icon, optional auto-timestamp

---

### 5. Preview & Send

The **Preview** tab (center panel) updates live as you type.  
The **JSON** tab shows the exact payload object.  
The **Console** tab logs every send attempt and response.

Hit **⚡ Send Webhook** to deliver the message.

---

## 📁 Project Structure

```
xhub-embed-sender/
│
├── index.html                  # Entire application (self-contained)
│
├── README.md                   # This file
├── LICENSE                     # MIT License
├── CHANGELOG.md                # Version history
├── CONTRIBUTING.md             # Contribution guidelines
├── SECURITY.md                 # Security policy
│
├── .github/
│   ├── workflows/
│   │   └── deploy.yml          # GitHub Pages auto-deploy workflow
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md       # Bug report template
│       └── feature_request.md  # Feature request template
│
└── docs/
    └── preview.png             # Screenshot for README
```

---

## 🌐 Deployment

### GitHub Pages (Free Hosting)

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **`main` branch → `/ (root)`**
4. Your tool will be live at:  
   `https://YOUR_USERNAME.github.io/xhub-embed-sender/`

Or use the included GitHub Actions workflow for automatic deployment on every push:

```yaml
# .github/workflows/deploy.yml — already included
# Push to main → auto-deploys to GitHub Pages
```

### Netlify / Vercel (One-Click)

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

Just point either platform at this repo — no build command needed, publish directory is `/`.

---

## 🔐 Security & Privacy

- **No data is collected.** xHub makes no requests except directly to Discord's API when you click Send.
- **Webhook URLs** are stored only in your own browser's `localStorage` — never transmitted anywhere.
- **No analytics, no trackers, no CDN calls** except Google Fonts (font loading only).
- Treat your webhook URLs like passwords — anyone with a webhook URL can post to that channel.

> **Tip:** If a webhook URL is ever compromised, delete it immediately from Discord's Integrations settings.

---

## 🎨 Themes

| Theme | Accent | Description |
|---|---|---|
| **Blue Steel** | `#2080e0` | Default — cool metallic blue on void black |
| **Teal Chrome** | `#00a89e` | Cyber teal with dark chrome panels |
| **Deep Purple** | `#8040e0` | Rich purple glow on dark background |
| **Amber Forge** | `#cc8000` | Warm amber industrial tones |

Switch themes instantly using the color buttons in the top-right header.

---

## 🛠️ Customization

Since everything lives in one `index.html` file, customization is straightforward:

**Change default theme colors** — edit CSS variables in `:root` at the top of `<style>`

**Add more themes** — add a new `.theme-X` CSS class and a button in `.theme-switcher`

**Change fonts** — swap the Google Fonts link and update `font-family` in `:root`

**Add more bot identity options** — extend `buildPayload()` in the `<script>` section

---

## 📋 Discord Webhook Payload Reference

xHub constructs a standard Discord webhook payload:

```json
{
  "content": "Optional plain text message",
  "username": "Custom Bot Name",
  "avatar_url": "https://example.com/avatar.png",
  "tts": false,
  "embeds": [
    {
      "color": 2130144,
      "author": {
        "name": "Author Name",
        "url": "https://example.com",
        "icon_url": "https://example.com/icon.png"
      },
      "title": "Embed Title",
      "url": "https://example.com",
      "description": "Embed description text",
      "fields": [
        { "name": "Field Name", "value": "Field Value", "inline": true }
      ],
      "image": { "url": "https://example.com/image.png" },
      "thumbnail": { "url": "https://example.com/thumb.png" },
      "footer": {
        "text": "Footer text",
        "icon_url": "https://example.com/footer-icon.png"
      },
      "timestamp": "2025-01-01T00:00:00.000Z"
    }
  ]
}
```

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

**Quick contribution guide:**

```bash
# 1. Fork the repository
# 2. Create your feature branch
git checkout -b feature/your-feature-name

# 3. Make your changes to index.html
# 4. Test in multiple browsers

# 5. Commit with a clear message
git commit -m "feat: add your feature description"

# 6. Push and open a Pull Request
git push origin feature/your-feature-name
```

**Commit message convention:**

| Prefix | Use for |
|---|---|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `style:` | UI/CSS changes |
| `docs:` | Documentation only |
| `refactor:` | Code restructure, no behavior change |
| `chore:` | Maintenance, tooling |

---

## 🐛 Known Limitations

- Discord limits embeds to **10 per message** — xHub currently sends 1 embed per message
- Embed fields are limited to **25** by Discord's API
- File attachments are **not supported** (Discord webhook API limitation for JSON payloads)
- Some markdown features (e.g. block quotes, code blocks) are previewed in simplified form

---

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for full version history.

---

## 📄 License

MIT © 2025 — see [LICENSE](LICENSE) for full text.

---

<div align="center">

**Made with ⚡ by the xHub project**

*If this tool helped you, consider giving it a ⭐ on GitHub*

</div>
