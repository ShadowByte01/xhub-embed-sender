# Setup & Deployment Guide

Complete instructions for running, hosting, and customizing xHub Embed Sender.

---

## Local Usage (Simplest)

No setup required. xHub is a single HTML file.

1. Download or clone this repository
2. Open `index.html` in any modern browser
3. That's it — no install, no build, no server

```bash
git clone https://github.com/YOUR_USERNAME/xhub-embed-sender.git
cd xhub-embed-sender
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

---

## Hosting on GitHub Pages

GitHub Pages is the recommended free hosting option.

### Method A — Manual (Settings UI)

1. Push your repository to GitHub
2. Go to your repository → **Settings** → **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Set branch to `main`, folder to `/ (root)`
5. Click **Save**
6. Wait ~60 seconds, then visit:
   ```
   https://YOUR_USERNAME.github.io/xhub-embed-sender/
   ```

### Method B — GitHub Actions (Auto-Deploy)

The included `.github/workflows/deploy.yml` automatically deploys on every push to `main`.

1. Push the repository to GitHub (including the `.github/` folder)
2. Go to **Settings** → **Pages** → set Source to **GitHub Actions**
3. Push any commit to `main` — deployment runs automatically
4. Check the **Actions** tab for deployment status

---

## Hosting on Netlify

1. Log in to [netlify.com](https://netlify.com)
2. Click **Add new site** → **Import an existing project**
3. Connect your GitHub account and select this repository
4. Set:
   - **Build command:** *(leave empty)*
   - **Publish directory:** `.` (or leave as default)
5. Click **Deploy site**
6. Your site is live instantly at a `*.netlify.app` URL

---

## Hosting on Vercel

1. Log in to [vercel.com](https://vercel.com)
2. Click **Add New** → **Project**
3. Import this repository from GitHub
4. Set:
   - **Framework Preset:** Other
   - **Output Directory:** `.`
5. Click **Deploy**
6. Live at `*.vercel.app` instantly

---

## Self-Hosting (Nginx / Apache)

Since this is a static HTML file, any web server works.

### Nginx

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /var/www/xhub-embed-sender;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### Apache

```apache
<VirtualHost *:80>
    ServerName yourdomain.com
    DocumentRoot /var/www/xhub-embed-sender
    DirectoryIndex index.html
</VirtualHost>
```

---

## Customization

### Changing Theme Colors

Open `index.html` and find `:root` inside `<style>`. Edit the CSS variables:

```css
:root {
  /* Change these to your preferred colors */
  --blue-bright: #4da8ff;
  --blue-glow:   #2080e0;
  --teal:        #00d4c8;
  --green:       #00e87a;
  /* etc. */
}
```

### Adding a New Theme

Add a CSS class after the existing theme classes:

```css
body.theme-rose {
  --blue-bright: #ff6090;
  --blue-glow:   #cc2060;
  --blue-deep:   #500020;
  --blue-accent: #800040;
}
```

Then add a button in the `.theme-switcher` div in the HTML:

```html
<button class="theme-btn"
  style="background:linear-gradient(135deg,#500020,#cc2060)"
  title="Rose Neon"
  onclick="setTheme('rose')"
  data-t="rose">
</button>
```

### Changing the Default Webhook

To pre-fill a webhook URL on load, add this to the end of the `<script>` block:

```javascript
// Pre-fill webhook URL on load
document.getElementById('webhookUrl').value = 'YOUR_WEBHOOK_URL_HERE';
```

> ⚠️ Never commit a real webhook URL to a public repository.

---

## Browser Compatibility

| Browser | Status |
|---|---|
| Chrome 90+ | ✅ Full support |
| Firefox 88+ | ✅ Full support |
| Safari 15+ | ✅ Full support |
| Edge 90+ | ✅ Full support |
| Opera 76+ | ✅ Full support |
| IE 11 | ❌ Not supported |

---

## Troubleshooting

**"404: NOT_FOUND" when trying to validate**
→ The webhook URL is incorrect, the webhook was deleted, or the channel no longer exists. Regenerate the webhook in Discord.

**Messages not sending**
→ Check the Console tab for the error. Common causes: invalid URL format, Discord rate limiting (wait a few seconds), or network issues.

**Saved webhooks disappeared**
→ localStorage was cleared (browser data wipe, private/incognito mode, or browser settings). Re-add your webhooks.

**Preview not updating**
→ Click the **Refresh** button in the center panel header, or scroll to the top of the preview area.

**Embed colors look wrong in preview**
→ The preview uses a Discord-accurate dark embed background. Colors may appear slightly different in Discord light mode.
