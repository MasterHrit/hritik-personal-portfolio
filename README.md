# Hritik's Personal Portfolio

A single-page personal portfolio built with **HTML, custom CSS and Flask** (no CSS framework). It follows the system light/dark setting and has a manual theme toggle.

## Structure
- `templates/index.html` + `static/css/style.css` — the Flask version
- `docs/index.html` + `docs/style.css` — the static copy served by GitHub Pages. Keep it in sync with the Flask files; only the stylesheet link differs.

## Run locally

1. Install Python 3.10 or newer.
2. Open a terminal in this project folder.
3. (Recommended) Create and activate a virtual environment:

   **Windows PowerShell**
   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   **macOS/Linux**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Start Flask:
   ```bash
   python app.py
   ```
6. Open http://127.0.0.1:5000 in your browser.
