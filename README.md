# RECALL

**Upload your notes. Let the learning begin.**

RECALL is a browser-based study platform that turns lecture notes (PDF, Word .docx, PowerPoint .pptx and .txt) into flashcards using rule-based text processing, then lets you study them with flip cards, take auto-generated quizzes, track your progress and focus with a Pomodoro timer.

- No AI services, API keys, accounts, backend or database.
- Documents are processed locally in the browser and are never uploaded.
- Decks, progress and quiz history are stored in the browser (IndexedDB), with JSON backup export and import.

## Live site

Once GitHub Pages is enabled (see below), the app is available at:

`https://<your-username>.github.io/<repository-name>/`

## How flashcards are generated

RECALL applies text rules, not AI:

1. **Definitions** — sentences such as “X is defined as…”, “X refers to…”, “X is the process of…”, “X means…”, “X is known as…”, plus glossary-style “Term: definition” lines.
2. **Headings** — headings and slide titles become questions answered by the content beneath them.
3. **Key terms** — frequently repeated meaningful terms (stop words excluded) become fill-in-the-blank cards.
4. **Lists** — bullet and numbered lists under headings like “Types of…”, “Advantages of…” or “Stages of…” become list-recall cards.
5. **Important sentences** — relationships (“leads to”, “consists of”, “depends on”…) and dates become recall or fill-in-the-blank cards.

Duplicates, page numbers, references and incomplete fragments are filtered out, and every card keeps its source page, slide or section. Always review generated cards before studying.

## Libraries

Loaded from cdnjs the first time a file type needs them (only the library is downloaded; your files stay on your device):

- [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 — PDF text extraction
- [Mammoth.js](https://github.com/mwilliamson/mammoth.js) 1.6.0 — Word .docx extraction
- [JSZip](https://stuk.github.io/jszip/) 3.10.1 — PowerPoint .pptx extraction

Fonts: Plus Jakarta Sans and Inter from Google Fonts.

## Deploying on GitHub Pages

1. Create a new public repository on GitHub and upload `index.html`, `README.md` and `.nojekyll` to the root of the `main` branch.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute or two the site appears at the address shown on that page.

## Limitations

- Scanned or image-only PDFs need selectable text; OCR is not included.
- Password-protected files and the old .doc / .ppt formats must be re-saved first.
- Data lives in each visitor’s own browser. Clearing site data erases it, so export backups regularly.
