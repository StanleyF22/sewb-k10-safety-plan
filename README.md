# First Nations Youth SEWB Check-In & Cultural Safety Plan

A zero-storage, single-file HTML5 web application combining **three regional editions** of the Social and Emotional Wellbeing (SEWB) Youth Check-In & Cultural Safety Plan with a live switcher:

* **Kimberley Youth** — 4WD & Boab Country edition (pindan/teal theme)
* **Far North QLD** — Rainforest Spirit Tree edition (green/ochre theme)
* **Torres Strait** — Dinghy & Reef edition (reef blue/teal theme)

## Key Features
* **One-tap region switching:** Instantly updates palette, SVG metaphor, language, narrator voice script, and local support numbers while carrying over the user's current SEWB and K10 answers.
* **Interactive SVG wear & distress indicators:** Visualizes how each domain is travelling alongside the K10 psychological distress score (10–50).
* **Voice & pictorial accessibility:** Built-in natural Web Speech API read-aloud narrator, AU voice selector, pace control, one-tap picture chips, and voice-to-text dictation.
* **2-page printable A4 PDF:**
  * **Page 1:** User & Family Safety Plan with visual snapshot and emergency contacts.
  * **Page 2:** Clinical Summary with K10 item breakdown, SEWB domain status, and notes space.
* **Zero-storage privacy:** All data stays strictly in browser RAM—nothing is stored, logged, or sent to any server (aligned with Australian Privacy Principles).

## Deploy on GitHub Pages
1. Upload all files in this repository to your GitHub repo (`index.html`, `README.md`, `LICENSE`, `.nojekyll`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, then click **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Files Included
* `index.html` — Complete self-contained application
* `README.md` — Project overview and GitHub Pages setup instructions
* `.nojekyll` — Disables Jekyll processing on GitHub Pages
* `LICENSE` — MIT License
