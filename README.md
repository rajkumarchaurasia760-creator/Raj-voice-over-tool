# Gemini Voiceover Studio (Multi-Language & Emotion TTS)

Single-file, 100% client-side web app built for **GitHub Pages** — bina kisi backend server ya build tool ke seedha chalta hai.

## Features
- **Local API Key Only:** User apni Gemini API Key browser me daalta hai (`localStorage` me save hoti hai, kabhi hardcode nahi hoti).
- **Editable TTS Model:** Default `gemini-2.5-flash-preview-tts` (user change bhi kar sakta hai).
- **Voice & Gender Filter:** Male (`Puck`, `Charon`, `Fenrir`, `Orus`) aur Female (`Kore`, `Aoede`, `Leda`, `Zephyr`).
- **Multi-Language Support:** Hindi, Hinglish, English (India/US), Bhojpuri/Maithili, Bengali, Marathi, Tamil, Telugu, Gujarati, Punjabi, Urdu, Spanish, French, German, Arabic, Japanese, Korean + Custom Language.
- **9 Emotion / Expression Presets** + Custom Speed/Style/Pause note.
- **Long Script Chunking & Single WAV Download:** Lambi script safe chunks me tootkar sequential API calls ke baad ek hi `.wav` file (`voiceover.wav`) me merge hoti hai with waveform preview.
- **Light / Dark Mode** aur mobile-friendly bilingual UI.

## GitHub Pages par Live kaise karein (Step-by-Step)

### Option A — Sabse Aasaan (Sirf `index.html` upload karein)
1. GitHub par **New repository** banayein (e.g. `gemini-voiceover-studio`) aur visibility **Public** rakhein.
2. Repo open karke **Add file -> Upload files** par click karein.
3. Sirf `index.html` (aur chahein to `.nojekyll`) upload karke **Commit changes** dabayein.
4. Repo ke **Settings -> Pages** me jayein.
5. **Source** me **Deploy from a branch** chunein, Branch me `main` aur folder `/ (root)` select karke **Save** karein.
6. 1-2 minute me aapka app live ho jayega:
   `https://<your-username>.github.io/<repo-name>/`

### Option B — Automatic GitHub Actions se Deploy karein
1. Pura static setup (`index.html`, `.nojekyll`, aur `.github/workflows/deploy.yml`) apne `main` branch par push karein.
   - Dhyan rakhein: `.env` ya koi bhi secret key kabhi push mat karein.
2. Repo ke **Settings -> Pages** me jayein.
3. **Build and deployment -> Source** me **GitHub Actions** select karein (is step ke bina `actions/configure-pages` me `HttpError: Not Found` error aata hai).
4. **Actions** tab me jakar `Deploy static content to GitHub Pages` workflow ko select karke **Re-run all jobs** (ya `Run workflow`) par click karein — aapka app live ho jayega!

## Free Hosting & Troubleshooting Checklist
- **Public Repository:** Free GitHub account par GitHub Pages sirf **Public** repository ke liye free hota hai (Private repo par Pages ke liye GitHub Pro/paid plan chahiye).
- **Workflow error (`HttpError: Not Found`):** Repo ke **Settings -> Pages -> Source: GitHub Actions** enable karein, phir **Actions -> Re-run all jobs** dabayein.
- **Node.js 24 ready:** Workflow updated Node.js 24 actions (`actions/checkout@v6`, `actions/configure-pages@v6`, `actions/upload-pages-artifact@v5`, `actions/deploy-pages@v5`) use karta hai.

## Important Note
- Ye app 100% browser me chalta hai. Koi server ya `.env` secret required nahi hai.
- Site kholne ke baad apni Gemini API Key **API Key & Model** section me daalkar **Save Key (Local)** par click karein.
