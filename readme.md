# 🎨 Learn & Play — Toddler Learning Game

A simple, fun, zero-dependency HTML game built for toddlers to practice **colors**, **shapes**, and **numbers**. No app store, no install, no internet required after download. Just open the file and play.

Built for my 29-month-old. 👶

---

## 🎮 Features

- **3 game modes** — Colors, Shapes, Numbers (1–10)
- **Big chunky tap targets** designed for little fingers
- **Voice feedback** — speaks the answer out loud on correct tap
- **Confetti + celebration screen** on every correct answer
- **Gentle shake** on wrong tap — no scary sounds or punishment
- **Star tracker** — 5 stars per session
- **Zero dependencies** — single HTML file, no frameworks, no CDN, no internet needed

---

## 🚀 How to Run

Since this is a plain HTML file, you have a few options:

### Option 1 — GitHub Pages (recommended)
1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source to the `main` branch, root folder
4. Visit `https://yourusername.github.io/repo-name`
5. Bookmark it on any device ✅

### Option 2 — Run locally on desktop
1. Clone the repo
2. Double-click `index.html` — opens in your browser

### Option 3 — iPhone/iPad via Kodex
1. Download [Kodex](https://apps.apple.com/app/kodex/id1038574933) (free) from the App Store
2. Open `index.html` in Kodex
3. Tap the **▶ play button** to preview

---

## 📁 Project Structure

```
/
└── index.html    # The entire app — HTML, CSS, and JS in one file
└── README.md
```

Everything lives in a single self-contained file. No build step, no dependencies, no node_modules.

---

## 🛠 Built With

- Vanilla HTML, CSS, JavaScript (ES5)
- CSS animations for confetti, blob morphing, and celebrations
- Web Speech API for voice feedback
- Canvas API for confetti particles
- Zero external libraries or fonts

---

## 🧠 Why ES5?

The game is intentionally written in ES5 (`var`, classic functions, no arrow functions) for maximum compatibility with older iOS Safari versions, and to ensure it runs without errors when opened as a local file on iPhone.


---

## 📄 License

MIT — free to use, share, and modify.