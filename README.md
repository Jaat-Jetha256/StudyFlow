# 📚 StudyFlow — Student Study Planner, Notes & Calm Companion

![Static App](https://img.shields.io/badge/Architecture-Single--File%20HTML-blue?style=flat-square)
![Offline Ready](https://img.shields.io/badge/Offline-Ready%20%284GB%20RAM%20AI%29-emerald?style=flat-square)
![Privacy First](https://img.shields.io/badge/Privacy-100%25%20Local%20Storage-purple?style=flat-square)
![Mobile Friendly](https://img.shields.io/badge/Mobile-PWA%20Installable-orange?style=flat-square)

A lightweight, **zero-backend** study planner built for college and competitive exam students. Upload your syllabus or exam timetable (PDF, photo, or text), generate a realistic daily study routine with protected rest hours, track consistency on a markable confetti calendar, and clear mental clutter whenever exam stress hits.

> 🔗 **Live App:** `https://jaat-jetha256.github.io/StudyFlow/`

---

## ✨ Key Features

- **📄 Smart Syllabus & Timetable Intake**
  - Supports **Both Syllabus + Timetable**, **Only Syllabus**, or **Only Timetable** modes.
  - **Local PDF Reading (`PDF.js`):** Extracts text from text-based college syllabus PDFs directly in your browser.
  - **Image / Photo Support (`Tesseract.js` + Vision):** Auto-compresses phone photos of date sheets and reads them via offline OCR or Vision AI.
  - **30-Second Confirmation Checklist:** Edit subjects, chapters, and exam dates before generating your routine.
- **🗓️ Markable Days Calendar + Localized Confetti**
  - Color-coded progress tracking (*Full Win*, *Partial*, *Rest/Buffer*, *Exam Day*, *Missed*).
  - Clicking a completed day triggers a crisp localized confetti burst (automatically muted in **Calm Mode**).
  - Tap any date to open the **Day Drawer** with that day's *Tasks*, *Notes*, *Thoughts*, and manual status overrides.
- **⏱️ Dual Focus Timer & Protected Rest Hours**
  - **Stopwatch (Default)** for pressure-free flow tracking, plus optional **Countdown** (`25m`, `50m`, or custom).
  - **Optional Daily Rest Hours:** Schedule guilt-free daily recharge breaks with a dedicated Break Timer that never inflates study focus stats.
  - **"I Missed Days" Rebalancer:** Redistributes overdue tasks into buffer slots without crashing your exam schedule.
- **📝 Revision Notes & "Feeling Overwhelmed?" Companion**
  - Auto-saved local study notes library with structured exam summaries, keywords, flowcharts, and common exam traps.
  - Private brain-dump modal (with voice dictation support) that separates emotional clutter from academic blockers and suggests **one 10-minute starter task**.
- **🌙 Dark Mode & Calm Mode**
  - Automatic system theme detection with manual toggle, plus a **Calm Mode** toggle to disable animations for distraction-free studying.

---

## 🤖 Privacy-First Hybrid AI (`AI Hub` Tab)

No servers, no accounts, and no hardcoded API keys. Everything runs in your browser across three automatic tiers:

| Mode | How It Works | Best For |
| :--- | :--- | :--- |
| **1. Bring Your Own Gemini Key *(Optional)*** | Paste your own free Gemini API key in **AI Hub**. Saved privately in your browser's `localStorage` and **excluded** from JSON backups. | Scanning messy/handwritten timetable photos, scanned PDFs, and detailed revision notes. |
| **2. Offline Local AI *(4 GB RAM Friendly)*** | Opt-in in-browser models (`SmolLM2 360M` ~250 MB or `Qwen2.5 0.5B` ~380 MB) powered by `Transformers.js` with a 1-click **Unload (Free RAM)** button. | 100% offline/private brain-dumps and text summaries on phones or budget laptops. |
| **3. Zero-RAM Instant Fallback** | Built-in local parser, `PDF.js`, `Tesseract.js` OCR, structured note templates, and keyword thought-sorter. | Instant performance with zero downloads and zero internet. |

---

## 🚀 Quick Start & Deployment

### Deploy Your Own Copy on GitHub Pages (Free)
1. **Fork** or create a new **Public** repository containing `index.html`.
2. Go to **Settings → Pages**.
3. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
4. Wait ~1 minute and open your live `https://your-username.github.io/your-repo/` link.

### Install on Mobile Phone (PWA)
- **Android (Chrome / Edge / Brave):** Open the live HTTPS link → tap **⋮ Menu → Add to Home screen / Install app** (or use the install button inside **AI Hub**).
- **iPhone (Safari):** Open the live HTTPS link → tap **Share** → **Add to Home Screen**.

---

## 🛠️ Built With

- **Frontend:** Single-file HTML5, Tailwind CSS, Vanilla JavaScript
- **Client-Side Document Tools:** `PDF.js` (local PDF text extraction) & `Tesseract.js` (offline image OCR)
- **In-Browser Local AI:** `Transformers.js` (ONNX / WebAssembly)
- **Storage:** Browser `localStorage` with 1-click JSON Export / Import backup

---

## 🔐 Privacy & Data Safety

- All tasks, calendar logs, notes, and thought dumps stay **100% on your device** (`localStorage`).
- No analytics, no tracking scripts, and no external database.
- If you add a personal Gemini API key in **AI Hub**, it is stored separately from your study data and never included in exported JSON backups.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---
