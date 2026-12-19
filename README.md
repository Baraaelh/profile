# Baraa Al-Haddad | Personal Portfolio

Portfolio of **Baraa Al-Haddad**, Mobile Application Engineer. I build Flutter apps and AI agents.

## 🌐 Live Website

[baraaelh.github.io/profile](https://baraaelh.github.io/profile/)

## 📌 About the Project

A single-page, bilingual (English / Arabic with RTL) portfolio. The whole homepage is one self-contained `index.html` file: styles, scripts and images are embedded in it. Each project also has its own case-study page.

**Sections:** Hero, About, Journey, Flutter, AI agents, Projects, Field work, Teaching, Services, University, Skills, Contact.

## 🛠️ Technologies

- HTML5, CSS3 (CSS variables, responsive layout)
- Vanilla JavaScript (language toggle, project modals, lightbox, animations)
- Three.js (3D hero ring, loaded from cdnjs)
- Embedded images and icon, no build step

## 📂 Project Structure

```text
profile/
│
├── index.html        # the whole homepage (self-contained)
│
├── work/             # case-study pages
│   ├── rajeali.html
│   ├── multicam.html
│   ├── pharmacylink.html
│   ├── farah.html
│   └── ...
│
├── css/ fonts/ images/   # assets used by the case-study pages
│
└── README.md
```

## 🚀 Deployment

Hosted with GitHub Pages from the `profile` repository.

1. Upload `index.html` to the repository root (same name, so it replaces the old one).
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**, then `main` and `/ (root)`.
4. The site is live at `https://baraaelh.github.io/profile/` after a minute or two.

If an update does not show, open the page with `?v=2` or press `Ctrl+Shift+R`; GitHub Pages caches for a few minutes.

## 🎨 Customization

- **Content:** edit the text in `index.html`. Arabic text lives in the `data-ar` attributes.
- **Colors:** change the CSS variables at the top of the `<style>` block.
- **Images:** embedded as base64. To swap one, replace its `data:image/...` string.
- **Language:** the EN / AR button in the navigation switches language and direction.

## 📄 License

This project showcases my personal portfolio and development work.

---

**Designed and developed by Baraa Al-Haddad.**
