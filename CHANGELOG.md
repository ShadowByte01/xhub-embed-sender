# Changelog

All notable changes to xHub Embed Sender will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] — 2025-03-16

### Added
- Initial release of xHub Embed Sender
- Discord webhook URL input with save, load, delete, and validate support
- localStorage persistence for up to 12 webhook URLs
- Bot identity override — custom username and avatar URL per message
- Full message content input with Discord markdown support
- Complete Discord embed builder:
  - Accent color picker with hex sync
  - Author (name, URL, icon)
  - Title with optional clickable URL
  - Description with markdown rendering
  - Dynamic fields editor (add/remove, inline toggle)
  - Image and thumbnail URL inputs
  - Footer text, icon, and auto-timestamp toggle
- Live Discord-accurate message preview (updates on every keystroke)
- JSON payload viewer tab
- Console / activity log tab with timestamped entries
- JSON template export (downloads `.json` file)
- JSON template import (loads from `.json` file)
- TTS (text-to-speech) toggle
- Reset all fields with confirmation
- 4 UI themes: Blue Steel, Teal Chrome, Deep Purple, Amber Forge
- Send flash animation on successful delivery
- Toast notification system (success / error / info)
- Collapsible sidebar sections
- Zero dependencies — single self-contained HTML file
- Zero backend — all data stays in the browser

---

## [Unreleased]

### Planned
- Multiple embeds per message (up to Discord's limit of 10)
- Embed template library with named presets
- Button component builder (Discord components v2)
- Keyboard shortcut: `Ctrl+Enter` to send
- Drag-and-drop field reordering
- Color palette presets
- Message scheduling (with copy-to-clipboard for later use)
- Dark/light mode toggle
- Mobile-responsive layout improvements
