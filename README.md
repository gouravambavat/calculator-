# Love Chemistry Calculator ❤️

> *Discover the magic between two hearts.*

A beautiful, fully responsive romantic love compatibility calculator with glowing heart animations, floating particles, rose petal effects, and a Web Audio API melody.

---

## 📁 File Structure

```
love-calculator/
├── index.html      ← Main page (semantic HTML5, ARIA labels)
├── style.css       ← All styles (responsive, dark, glassmorphism)
├── app.js          ← JavaScript (Canvas, Quotes, Calculator, Music)
├── netlify.toml    ← Deploy on Netlify (drag & drop)
├── vercel.json     ← Deploy on Vercel (CLI or dashboard)
└── README.md       ← This file
```

---

## 🚀 Deploy in 60 Seconds

### Option 1 — Netlify (Easiest, Free)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag & drop this entire folder
3. Done — live URL in seconds ✅

### Option 2 — Vercel (Free)
```bash
npm i -g vercel
cd love-calculator
vercel --prod
```

### Option 3 — GitHub Pages (Free)
1. Push this folder to a GitHub repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, root `/`
4. Your site is live at `https://<username>.github.io/<repo>`

### Option 4 — Any Static Host
Upload all files to any web host that serves static HTML.  
Works on: Hostinger, Bluehost, 000webhost, Render, Cloudflare Pages, Firebase Hosting, etc.

### Option 5 — Local Preview
```bash
# Python
python3 -m http.server 3000

# Node
npx serve .

# Then open: http://localhost:3000
```

---

## ✨ Features

| Feature | Details |
|---|---|
| 💖 Love Calculator | Deterministic score (same couple = same result) |
| 🎨 Visual FX | Canvas particles, floating hearts, rose petals, sparkles, heart explosion |
| 💗 Heart Meter | SVG fills from bottom to top with animated percentage |
| 🎵 Music | Web Audio API romantic melody toggle |
| 📱 Responsive | Mobile-first, works on all screen sizes |
| ♿ Accessible | ARIA labels, roles, focus styles, reduced-motion support |
| 🔗 Share | WhatsApp, Instagram caption copy, clipboard copy |
| 💬 Quotes | 8 rotating love quotes with dot navigation |
| 💝 Advice | 3 romantic love advice cards |
| 🔒 Secure | Security headers via netlify.toml / vercel.json |

---

## 🛠 Customisation

### Change the colour palette
Edit the `:root` variables at the top of `style.css`:
```css
:root {
  --rose:    #ff2d6b;   /* Primary pink-red */
  --violet:  #6b1fa6;   /* Deep purple */
  --lavender:#c77dff;   /* Light purple */
  --petal:   #ffb3cc;   /* Soft pink text */
  --deep:    #1a0a2e;   /* Background */
}
```

### Add more quotes
In `app.js`, append to the `QUOTES` array:
```js
{ text: 'Your quote here.', author: '— Author Name' },
```

### Add more love messages
In `app.js`, append to `LOVE_MESSAGES`:
```js
'Your custom romantic message here.',
```

### Change score ranges
Edit `RESULT_TIERS` in `app.js`:
```js
{ min: 90, label: 'Perfect Soulmates 💍' },
{ min: 70, label: 'True Love 💖' },
{ min: 50, label: 'Good Chemistry ❤️' },
{ min: 0,  label: 'Friendship With Hidden Love 💞' },
```

---

## 📸 OG Image

For social sharing previews, add an `og-image.png` (1200×630px) to the root folder.  
Update the path in `index.html` if needed:
```html
<meta property="og:image" content="og-image.png">
```

---

## 📄 License

Free to use and modify for personal and commercial projects.

---

*Made with ❤️ for love — Created by Mr Gourav*
