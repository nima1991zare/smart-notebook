# 📓 Smart Notebook — Phase 1 (دفتر هوشمند دانشجویی)

Offline-first PWA for students (Persian + English):
- ✍️ Write / handwriting notes
- 📷 Board scanner: take a photo → fix 4 corners (perspective) → enhance → insert **exactly like the board** (shapes, circuits, formulas stay sharp, high-res)
- 🎙️ Offline Persian speech-to-text: record professor → Whisper (fa) runs **on-device in browser** → editable Persian text + saved audio

## Run (30 seconds)
No build needed. Just serve the folder (service worker needs http):

```powershell
cd "C:\Users\nima1\OneDrive\Desktop\notebook"
npx serve .
# or: python -m http.server 8000
```
Then open `http://localhost:3000` (or :8000) on laptop **and phone** (same Wi-Fi).
On phone: use Chrome → ⋮ → Add to Home Screen (installable PWA, works offline).

## How each Phase-1 requirement is met
1. **Write notes**: text blocks (RTL Persian), handwriting canvas (pen/highlighter/eraser + line/rect/circle/arrow for circuits/shapes), divider blocks.
2. **Board photo → notebook exactly**: `js/scanner.js` does pure-JS inverse perspective warp with bilinear sampling (no server), manual 4-point adjust with touch, `high-res up to 2000px` + JPEG 0.92, filters: whiteboard / original / document / blackboard / gray. Zoomable insert with caption.
3. **Offline Persian STT**: `js/voice.js` uses `@xenova/transformers` Whisper `tiny.fa`/`base.fa` cached after first download → fully offline. Includes online fallback (Web Speech fa-IR) for speed. Audio saved in IndexedDB so you can re-listen.
4. **Accuracy/placement**: full-resolution warp, no auto-crop that cuts circuits; editable transcription; all data in localStorage + IndexedDB (offline persistent).

## First-time model download (one time)
1. Open voice modal → select `tiny.fa` (mobile) → `⬇ دانلود مدل آفلاین`
2. Needs internet once (~75–150MB). After `✓ آماده آفلاین`, airplane mode still transcribes.

## Files
- `index.html` — PWA shell + modals
- `css/style.css` — RTL responsive UI
- `js/db.js` — localStorage + IndexedDB
- `js/scanner.js` — perspective + enhance
- `js/draw.js` — handwriting
- `js/voice.js` — offline fa STT
- `js/app.js` — notebooks/blocks
- `sw.js`, `manifest.webmanifest` — offline install

## Ready for Phase 2
Send your Phase-2 prompt (e.g. cloud sync, OCR Persian/English formulas, auto-summarize, exam mode, sharing). State is clean JSON (`notebooks[].blocks[]`) so Phase 2 can build directly on it.

---

## 🤖 Continue with a new AI — Handoff (2026-11-08)
- **What:** Smart Notebook (دفتر هوشمند) — offline-first student PWA: notes, board-photo perspective scanner, on-device Persian speech-to-text (Whisper).
- **Built with:** Vanilla HTML/CSS/JS, `@xenova/transformers` (Whisper in-browser), service worker. No build step.
- **Run:** serve the folder over http — `npx serve .` or `python -m http.server 8000` — then open on laptop/phone; Add to Home Screen to install.
- **Change:** `js/scanner.js` (warp), `js/voice.js` (STT), `index.html`, `css/`. **Do NOT touch:** `sw.js` cache names casually (bumping breaks offline cache), `design-system/`.

---

### Built by Nima Zare

**Nima Zare** — Full-Stack Developer & Product Builder · Shiraz, Iran · remote worldwide

- Portfolio: [nimabuild.podu.dev](https://nimabuild.podu.dev/)
- GitHub: [@nima1991zare](https://github.com/nima1991zare)
- LinkedIn: [nima-zare-dev](https://www.linkedin.com/in/nima-zare-dev/)
- Email: nima1991zare@gmail.com
