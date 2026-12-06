# PitchMaster AI — Direct Sales & Network Marketing Training Simulator

**PitchMaster AI** is a self-contained, single-file interactive training simulator built to help direct sales, social retail, and network marketing professionals practice authentic first-contact conversations, transparent business disclosure, empathetic objection reframing, and non-pushy closing.

---

## Key Features

- **Zero-Dependency Single-File Architecture:** All HTML5, modern CSS variables (with automatic light/dark mode), inline SVG icons, and ES6 JavaScript live inside a single `index.html` file—running reliably via `file://` locally or on GitHub Pages, Netlify, and Vercel.
- **Bilingual Interface (`English` & `简体中文`):** Switch seamlessly between English and Simplified Chinese across the UI, sample brand presets, prospect personas, coaching feedback, and AI evaluation.
- **Customizable Brand & Offer Setup:** Configure your company name, business model angle, mission statement, and product/starter packages—or load industry presets (*Botanical Wellness*, *Smart Energy & Tech*, and *Clinical Skincare*) in one click.
- **Dynamic First-Contact Prospect Generator:** Practice with randomized prospect archetypes (*The Skeptical Analyst*, *The Busy Parent*, *The Burned-Out Former Rep*, *The Budget-Conscious Pragmatist*, and *The Social Connector*) in real-world settings where they have zero prior awareness of your brand.
- **4-Stage Conversation Tracker:** Tracks live progression across:
  1. **First Contact & Rapport**
  2. **Needs & Business Reveal**
  3. **Objection Handling**
  4. **Onboarding Invite**
- **Dual Training Modes & Realistic Trust Mechanics:**
  - **Novice Mode:** Multiple-choice dialogue scenarios with immediate **Sales Coach** pop-ups explaining trust shifts and coaching tips.
  - **Advanced AI Mode:** Free-text conversational responses evaluated by Google's `gemini-2.5-flash` API (with a 12-second timeout and automatic local heuristic fallback).
  - **Strict `±15%` Per-Turn Trust Clamping & Natural Closing Detection:** Prevents single-turn shortcuts and recognizes completed Stage 4 closes (`>= 80%` trust), recording your earned trust percentage as your final score.
- **Session Timer & Persistent Progress Analytics:** Includes a 30:00 countdown timer, post-session strengths/improvements breakdown, and `localStorage` session history tracking.

---

## Quick Start

1. **Run Locally:** Open `index.html` directly in any modern mobile or desktop web browser.
2. **Host Online:** Upload `index.html` (and this `README.md`) to a GitHub repository and enable **GitHub Pages** under **Settings > Pages** (`main` branch, `/ (root)` folder).
3. **Configure Gemini API Key (Optional for Advanced AI Mode):**
   - Click **AI Key** in the top navigation bar to save your key in `localStorage`, or append `?key=YOUR_GEMINI_API_KEY` to the URL.
   - If offline or unconfigured, Advanced AI Mode automatically falls back to the built-in heuristic coaching engine.

---

## Project Structure

```text
pitchmaster-ai/
├── index.html   # Complete self-contained application (HTML, CSS, SVGs, JS)
└── README.md    # Project overview and setup guide
```