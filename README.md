# RE:VIEW by KXYU

**Steal Knowledge. Ace Exams.**

RE:VIEW turns a lesson file into a word-for-word study reviewer and a set of quizzes. You drop in your slides, a Word file, a PDF or your own notes, and it builds a pink, table-based reviewer with a cheat sheet for every section. Then it quizzes you on that reviewer.

Everything runs in your browser. Your lesson files are never uploaded to a server.

🔗 **Live site:** [kxyuun.github.io/Re-View](https://kxyuun.github.io/Re-View/)

---

## Features

| Feature | What it does |
|---|---|
| **Hideout** | Upload lessons, paste notes, and see your saved lessons |
| **Intel Report** (Reviewer) | The pink reviewer: section banners, numbered topics, Term \| Description tables, speaker notes, ★ KEY POINT boxes, code blocks, the lesson's pictures, and a cheat sheet per section. The wording is kept exactly as it is in your file. |
| **Calling Card** (Export) | Download the reviewer as Word (.docx, which also opens in Google Docs), print it to PDF, or copy it as text |
| **Battle Mode** (Quiz) | Eight quiz modes, listed below |
| **Skill Cards** (Flashcards) | Flip cards with keyboard shortcuts |
| **Shadow Files** (Image quiz) | "Unknown #1" picture cards. Name each picture in your head, then reveal it. |
| **Target List** (Weak spots) | What's due now, open weaknesses, what you've fixed, progress per section, pairs you confuse, and a **Battle Record** chart of your results over time |
| **Listen Mode** | Reads the reviewer or a question aloud, with speed control |
| **Intel Exchange** | Export a lesson file and send it to classmates, so they can study it without processing the slides again |

### Battle Mode quiz modes

| Mode | Type |
|---|---|
| All-Out Review | Mixed. Weak and due items come first. |
| Knowledge Check | Terms ↔ definitions |
| Missing Intel | Fill in the blank, including code keywords |
| Visual Recon | Which topic is this picture from? |
| Bug Hunt | Code review: one line of real code was changed to add a bug, and you find the line |
| Target Practice | Only your missed items and the retests that are due |
| Double Trouble | The look-alike pairs you keep mixing up |
| Final Showdown | Exam mode: no answers, hints or score until the end |

After every answer, the **Intel Breakdown** shows the correct answer, what each wrong option actually means, and a link to that topic in the reviewer.

**How review works:** an item counts as fixed after **2 right answers in a row**. Missed items come back for a retest on **day 3 and day 7**.

---

## Supported files

- PowerPoint `.pptx`
- Word `.docx`
- PDF `.pdf` (it needs real text; scanned pictures of pages won't work)
- Markdown `.md` and plain text `.txt`
- Pasted notes
- Shared lesson files `.lesson.json`

Old `.ppt` and `.doc` files need to be saved as `.pptx` or `.docx` first.

### Tips for pasted notes

````
# Week 3: SQL Joins
## Join types
INNER JOIN: Only rows with a match in BOTH tables.
LEFT JOIN: ALL rows from the left table + matching right rows.

```sql
SELECT * FROM students s LEFT JOIN courses c ON s.course_id = c.id;
```
````

- `#` starts a section and `##` starts a topic.
- `Term: definition` on its own line becomes a table row and a quiz question.
- Put code between triple backticks so it can be used in Bug Hunt and the fill-in-the-blank quizzes.

---

## Privacy

- **Lessons are processed locally.** Files are read and turned into the reviewer inside your browser.
- **Lessons and progress are saved in your own browser** (IndexedDB). They don't sync to other devices or other people, and clearing your browser data deletes them. Export a lesson file if you want a backup.
- The site downloads a few open-source libraries the first time you use them (JSZip, PDF.js and docx, from cdn.jsdelivr.net). That means uploads need an internet connection.

### Navigator (optional, Claude only)

When RE:VIEW is opened as a page inside Claude, extra **Navigator** features show up:

- Claude-written questions: scenarios, which-is-NOT, predict the code output, and real bugs in your code
- "Ask Claude why" explanations after a wrong answer

These features send the section's text, or your pasted code, to Claude only when you press a Navigator button. **On the hosted website they are hidden, and everything else works without them.** The site needs no API keys, and none are included.

---

## Run or deploy it yourself

The whole app is a single file, `index.html`, with no build step and no server.

**On your own computer:** download `index.html` and open it in a browser.

**On GitHub Pages (free, the repo must be public):**
1. Upload `index.html` to the root of a public repository.
2. Go to **Settings → Pages**, set Source to **Deploy from a branch**, and choose **main** and **/ (root)**.
3. After 1–2 minutes the site is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

**On Netlify or Cloudflare Pages:** put `index.html` in a folder and drag the folder onto their deploy page.

**To update:** replace `index.html` with the new version. On GitHub, use **Add file → Upload files** and commit.

---

## Known limitations

- The reviewer is built by rules, not by AI. Files with clear structure work best: slide titles, `Term: definition` lines, bold labels and tables. A slide that's one long paragraph stays one paragraph and gives few questions.
- PDF tables and layouts are rebuilt from text positions, so complex layouts can come out a little messy.
- Bug Hunt's bugs outside Claude are made-up, one-line changes (for example `>=` → `>`, LEFT JOIN → RIGHT JOIN, a missing `;`). They train you to spot changes, but they aren't a full code review.
- Battle Record only counts answers made after the feature was added.
- Inside Claude, printing to PDF is blocked. Export to Word, then save that as PDF.

---

## Built with

Plain HTML, CSS and JavaScript in one file, with:
- [JSZip](https://stuk.github.io/jszip/) to read `.pptx` and `.docx`
- [PDF.js](https://mozilla.github.io/pdf.js/) to read `.pdf`
- [docx](https://docx.js.org/) to export Word files
- Fonts: Anton, Barlow Condensed and Inter (Google Fonts)

Visual style inspired by Japanese RPG menus. All graphics are original SVG and CSS, and no game assets are used.

---

**Designed & Developed by KXYU**
