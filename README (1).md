# Prompt Coach

A free, private tool that helps you write clearer AI prompts and estimates the size (tokens) of your text, PDF, Excel, CSV, JSON and image files for Claude, ChatGPT and Gemini.

- Runs entirely in your browser. Nothing you type or attach is uploaded.
- One file: `index.html`. No build step, no server, no API key.
- Counts are estimates (about ±20%). Each AI uses its own tokenizer.

## Use it
Open `index.html` in a browser, or visit the published page.

## Publish it (GitHub Pages)
1. Upload `index.html` and `og-image.png` to a public repository.
2. Settings → Pages → Deploy from a branch → `main` / root → Save.
3. Your site appears at `https://<your-username>.github.io/<repo-name>/`.
4. Edit `index.html` once: add the `og:image` line shown in the comment near the top, with your real address, so link previews show the picture.
5. Optional: set `FEEDBACK_URL` near the end of the script to show a feedback link.

## Independence
Prompt Coach is an independent tool. It is not made by, or affiliated with, Anthropic, OpenAI or Google.

## Third-party code (loaded from cdnjs when needed)
- pdf.js 3.11.174 (Apache-2.0) for reading PDFs
- SheetJS xlsx 0.18.5 (Apache-2.0) for reading Excel files
