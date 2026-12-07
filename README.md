# Muneer Zaatreh – CV

My software engineer CV, written in Markdown and shown as a one-page web page that can be saved as a PDF. Built with Kiro.

## Files
- `cv/cv.md` – the CV content.
- `app/index.html` – renders the CV and has a "Download PDF" button (uses the browser's Save as PDF).
- `cv/contact.json` – email and phone. Not committed (see `.gitignore`); the page shows `[add email]` / `[add phone]` without it.

## Run locally
```bash
cd app
ln -sfn . app && python3 -m http.server 8081
```
Open http://localhost:8081/app/

To show contact details, create `cv/contact.json`:
```json
{ "email": "you@example.com", "phone": "+000 00-000-0000" }
```
