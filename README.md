# ⚡ Electrónica General 5.º

> Course website for a 5th-year electronics class: theory, interactive simulations, exercises with hints, self-assessments and a teacher control panel — 16 topics.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Netlify Functions](https://img.shields.io/badge/Netlify%20Functions-00C7B7?style=flat-square&logo=netlify&logoColor=white) ![Netlify Blobs](https://img.shields.io/badge/Netlify%20Blobs-00C7B7?style=flat-square&logo=netlify&logoColor=white) ![KaTeX](https://img.shields.io/badge/KaTeX-008080?style=flat-square)

![Electrónica General 5.º](docs/screenshot.png)

## Overview
The teacher unlocks topics from a password-protected panel and students see them appear within seconds, without reloading. Topics go from linear circuits and Fourier/harmonics to PWM, measurement instruments, oscilloscopes, sensors (thermistors, LDR), diodes, LEDs, rectifiers and filters.

## Key features
- **16 topics**, each with theory, simulations, exercises (hints always, solutions on demand) and a quiz.
- **Teacher panel**: per-topic *visible / solutions / focus today* toggles and a free-text announcement banner.
- **Teacher mode** on the student site: hidden topics flagged, a lesson guide per topic (class sequence, common mistakes, questions to ask) and a **presentation mode** for screen sharing.
- Math rendered with **KaTeX** (vendored, works without CDN); light and dark themes.

## Architecture
- Static frontend (`index.html`, `docente.html`) + one serverless function (`netlify/functions/estado.mjs`) that stores course state in **Netlify Blobs**.
- Teacher authentication via the `DOCENTE_PASSWORD` environment variable.
- One self-contained file per topic in `js/temas/` — adding a topic is copying a file.

## Run locally
```bash
npm install
npm run dev        # local server with the function
# or a static preview (shows everything): python3 -m http.server
```

## Deploy
Netlify from Git (config in `netlify.toml`), then set `DOCENTE_PASSWORD`.

📘 Detailed guide (Spanish): [docs/GUIA.md](docs/GUIA.md)

---

## Author

**Guillermo Cuenya** — Senior QA Automation Engineer / SDET · Telecommunications Engineer  
[LinkedIn](https://www.linkedin.com/in/guillermoadriancuenya/) · [GitHub](https://github.com/guillermocuenya) · [Portfolio](https://guillermocuenya.github.io)
