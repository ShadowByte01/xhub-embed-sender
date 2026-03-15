# Security Policy

## Supported Versions

| Version | Supported |
|---|---|
| 1.x (latest) | ✅ Active |

---

## Reporting a Vulnerability

If you discover a security vulnerability in xHub Embed Sender, please **do not** open a public GitHub issue.

Instead, report it privately:

1. Open a [GitHub Security Advisory](../../security/advisories/new) (preferred)
2. Or email the maintainer directly (see GitHub profile)

Please include:
- A description of the vulnerability
- Steps to reproduce
- Potential impact
- Any suggested fix if you have one

You can expect an acknowledgement within **48 hours** and a resolution or status update within **7 days**.

---

## Security Design

xHub Embed Sender is designed with privacy and security in mind:

- **Zero server-side component.** The app runs entirely in your browser. No data is sent to any server except Discord's API (when you click Send).
- **Webhook URLs** are stored in `localStorage` in your browser only. They are never transmitted to any third party.
- **No analytics, no tracking, no telemetry** of any kind.
- **No authentication** is handled by this app — Discord webhook tokens are yours to manage.

---

## Important: Webhook URL Security

Discord webhook URLs act like API keys. If exposed:

- Anyone with the URL can **post messages** to your Discord channel
- Malicious actors could spam, impersonate bots, or send harmful content

**Best practices:**
- Never share your webhook URL publicly
- Never commit a webhook URL to a public repository
- If a webhook URL is leaked, **delete it immediately** via Discord → Channel Settings → Integrations → Webhooks
- Use channel-specific webhooks with the minimum required permissions
