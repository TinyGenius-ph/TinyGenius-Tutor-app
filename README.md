# 🌟 TinyGenius Tutor — Kids Learning Game App (v2.0)

A single-file, crash-free web app for private tutors managing multiple students on Android phones and tablets.

## ✅ What's Different in v2.0
- **Single HTML file** — no path issues, no broken links, no missing script errors
- **SPA architecture** — all screens switch without page navigation
- **Fully self-contained** — only SheetJS for Excel export is loaded from CDN
- **Zero crashes** — all game state is managed in-memory with clean resets

## 🚀 Setup
1. Place your `logo.png` in the same folder as `index.html`
2. Open `index.html` in Chrome on Android — that's it!
3. Use "Add to Home Screen" to install as a PWA

## 🔐 Login
- **Student:** Enter name + age (auto-registers on first login)
- **Tutor:** Password is `tutor1234`
  - To change: find `TUTOR_PASS:'tutor1234'` in the `<script>` and update it

## 🎮 Games
| Game | Description | Questions |
|------|-------------|-----------|
| Alphabet | Uppercase / Lowercase / Word Association | 10 |
| Counting | Count emoji objects 1–10 | 10 |
| Colors | Match color swatches to names | 10 |
| Shapes | Identify 8 different shapes | 10 |
| Memory | Flip & match emoji card pairs | 8 pairs |
| Spelling | Build words from letter tiles | 8 |
| Math | Addition / Subtraction / Multiplication (3 levels) | 10 |

## 📦 Files
```
index.html   ← The entire app (single file)
sw.js        ← Service worker (PWA offline)
manifest.json← PWA manifest
logo.png     ← Place your logo here
```

## 🌐 Deploy to GitHub Pages
```bash
git init
git add .
git commit -m "TinyGenius Tutor v2"
git remote add origin https://github.com/YOU/tinygenius.git
git push -u origin main
# Enable GitHub Pages → Settings → Pages → main branch → root
```

Your app will be live at `https://YOU.github.io/tinygenius/`
