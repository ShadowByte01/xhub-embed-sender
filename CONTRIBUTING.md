# Contributing to xHub Embed Sender

First off — thank you for taking the time to contribute! 🎉

This document explains how to contribute effectively, whether you're fixing a bug, proposing a feature, or improving documentation.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Coding Guidelines](#coding-guidelines)
- [Commit Message Format](#commit-message-format)

---

## Code of Conduct

By participating in this project, you agree to keep interactions respectful, inclusive, and constructive. Harassment or hostile behavior of any kind will not be tolerated.

---

## How Can I Contribute?

### 🐛 Reporting Bugs

Before opening a bug report, please:
1. Search existing [Issues](../../issues) to avoid duplicates
2. Test in a fresh browser window / incognito mode
3. Try clearing localStorage (`localStorage.clear()` in browser console)

When filing a bug, use the **Bug Report** issue template and include:
- Browser name and version
- Steps to reproduce
- Expected vs. actual behavior
- Screenshots if relevant

### 💡 Suggesting Features

Open a **Feature Request** issue. Describe:
- What problem the feature solves
- How you'd expect it to work
- Any Discord API references if relevant

### 🔧 Submitting Code

- **Bug fixes** — always welcome, open a PR directly
- **Small improvements** — open a PR directly
- **Large features** — open an issue first to discuss before writing code

---

## Development Setup

No build tools required. This is a single HTML file.

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/xhub-embed-sender.git
cd xhub-embed-sender

# Open in browser (any of these work)
open index.html
python3 -m http.server 8080
npx serve .
```

**Recommended editor:** VS Code with the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension for auto-reload on save.

---

## Pull Request Process

1. **Fork** the repository and create a branch:
   ```bash
   git checkout -b fix/your-fix-name
   # or
   git checkout -b feat/your-feature-name
   ```

2. **Make your changes** in `index.html` (and docs/README if needed)

3. **Test thoroughly:**
   - Test in Chrome, Firefox, and Safari if possible
   - Test with and without a saved webhook URL
   - Test all 4 themes
   - Test JSON import/export round-trip
   - Test the live preview updates correctly

4. **Commit** with a descriptive message (see format below)

5. **Push** your branch and open a Pull Request against `main`

6. Fill in the PR template and describe what changed and why

7. A maintainer will review, leave feedback, or merge

---

## Coding Guidelines

Since the entire project is one HTML file, keep these rules in mind:

### HTML / Structure
- Keep all logic in the single `<script>` block at the bottom
- All styles stay in the single `<style>` block in `<head>`
- No external JS or CSS files — keep it truly zero-dependency
- Maintain the three-panel layout structure

### CSS
- Use CSS custom properties (`var(--name)`) for all colors and theme values
- New theme classes go in the `:root` / `.theme-X` pattern
- Keep selectors flat — avoid deep nesting
- No inline styles except for dynamic values set via JavaScript

### JavaScript
- Vanilla JS only — no frameworks, no libraries
- Keep functions small and single-purpose
- All DOM IDs must be unique and descriptive
- Always update the live preview after any input change (`upv()`)
- Handle errors gracefully — log to console panel and show toast

### Performance
- `oninput` handlers should be lightweight (the preview re-render runs on every keystroke)
- Avoid `innerHTML` with unsanitized user content outside of the controlled preview area

---

## Commit Message Format

Use the conventional commits format:

```
<type>: <short description>

[optional body]

[optional footer]
```

**Types:**

| Type | When to use |
|---|---|
| `feat` | A new feature or capability |
| `fix` | A bug fix |
| `style` | CSS/UI changes with no logic change |
| `docs` | Documentation only changes |
| `refactor` | Code change that doesn't fix a bug or add a feature |
| `perf` | Performance improvement |
| `chore` | Build process, tooling, or maintenance |

**Examples:**

```
feat: add keyboard shortcut Ctrl+Enter to send message

fix: prevent XSS in embed description field rendering

style: increase contrast on disabled toggle states

docs: add webhook URL setup instructions to README
```

---

## Questions?

Open a [Discussion](../../discussions) or an [Issue](../../issues) — happy to help.
