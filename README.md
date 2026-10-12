# Nguyen Nam Hai — AI Research Portfolio

> AI Researcher · Computer Vision · Vision-Language Models · Generative AI · Multimodal Systems

Live portfolio: **[https://namhai1810.github.io/portfolio/](https://namhai1810.github.io/portfolio/)**

---

## 🚀 Deploy to GitHub Pages

### Step 1 — Create a GitHub repository

Name it `<your-username>.github.io` to get a free URL like `https://nguyennamhai.github.io`, or name it anything (e.g. `portfolio`) for `https://your-username.github.io/portfolio`.

### Step 2 — Push this folder

```bash
git init
git add .
git commit -m "Initial portfolio"
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select `Deploy from a branch`
3. Branch: `main`, folder: `/ (root)`
4. Click **Save**

Your site will be live in ≈ 60 seconds at the URL shown.

---

## 📁 Project Structure

```
profolio/
├── index.html          # Main single-page portfolio
├── style.css           # Premium dark academic styles
├── script.js           # Animations, lightbox, typed text
├── assets/
│   ├── profile.jpg
│   ├── CV_Nguyen_Nam_Hai.pdf
│   ├── best_graduate.jpg
│   ├── naver_ai.jpg
│   ├── samsung_ai.jpg
│   ├── samsung_algo.jpg
│   ├── soict2025.jpg
│   ├── vietfuture.jpg
│   ├── top10.jpg
│   ├── tutor_naver.jpg
│   └── ryt_gen1.jpg
└── README.md
```

---

## ✏️ Customization

### Update social links
Edit `index.html` and search for `href`:
- **GitHub**: Add `https://github.com/<your-username>` to the hero links section
- **arXiv**: The link auto-searches your name; update if needed

### Add a new publication
Copy a `<div class="pub-card">` block in the `#publications` section and fill in the details.

### Update CV
Replace `assets/CV_Nguyen_Nam_Hai.pdf` with your latest version (keep the same filename).

---

## 🎨 Design

- **Color palette**: Dark navy + Electric blue + Gold accents
- **Typography**: Inter (body) + Playfair Display (headings) + JetBrains Mono (code/dates)
- **Effects**: Glassmorphism cards, floating particles, typed hero text, scroll-reveal animations, certification lightbox
- **Responsive**: Mobile-first, works on all screen sizes

---

## 📜 License

MIT — feel free to adapt for your own portfolio.
