# How to update your website

Your site: **https://biz-datalab.github.io**

You update everything here on github.com, in your browser. After each change, the site
rebuilds itself automatically. It is usually live in **1–2 minutes**. To watch it, open the
**Actions** tab: a green check means done, a red cross means something needs fixing (see the end).

---

## 1. Diamond prices (every two weeks)

1. Export your four retailer CSV files as usual.
2. Rename each file so it **starts with the date**, for example:
   - `2026-11-13_natural_0.90-0.99.csv`
   - `2026-11-13_natural_1.00-1.49.csv`
   - `2026-11-13_lab_0.90-0.99.csv`
   - `2026-11-13_lab_1.00-1.49.csv`
3. Open the **prices** folder → **Add file** → **Upload files** → drag in the four files →
   **Commit changes**.

That's it. The site reads the carat weight and "Natural" / "Lab-Grown" from each listing title,
calculates the mean price per carat and the 95% confidence interval, and adds a new edition.
A comment is written automatically.

**Optional, your own comment:** in the prices folder choose **Add file → Create new file**,
name it `2026-11-13_comment.txt`, type your paragraph, and commit. It replaces the automatic comment.

**Excel workbook:** you can also simply send the four CSV files to Claude. Claude adds them, checks the comment,
and builds the Excel workbook for that edition (Summary, one sheet per cell with live formulas, and a History sheet
with every edition) and sends it to you. Workbooks are not published on the website, so keep your copies.
Every edition stays on the site in the Edition menu. The price history is not offered as a download.

---

## 2. AI Watch (videos, articles, papers)

**Use the form (easiest).** Bookmark this link:
https://github.com/Biz-Datalab/Biz-Datalab.github.io/issues/new?template=ai-watch.yml

1. Open the link (you must be signed in to GitHub as Biz-Datalab).
2. In the title box, replace `AI Watch: ` with the title of the video, article, or paper.
3. Paste the **Link**, choose the **Type** (Video, Article, or Paper), optionally add the **Source**. AI Watch shows titles only, with no comments.
4. Click **Create**.

Within about 2 minutes the item is on the website, and the form closes itself with the note
"Added to AI Watch". Only forms you submit are added; anyone else's are ignored.

**To edit or remove an item:** open **content/ai-resources.md** → pencil icon → change or delete
its block → **Commit changes**.

---

## 3. Experiential learning projects

Each project is one file in **content/projects/** (for example `thrive.md`) and gets its own story page.
Images go in a folder under **projects/** (for example `projects/thrive/`).

**Two page styles**
- **Full story** (long funded projects): copy **content/projects/thrive.md**.
- **Brief** (course and student projects): copy **content/projects/diamond-pricing.md**. It shows a one-paragraph summary
  and a gallery of results. Add `- size: wide` to a result to show it full width.

**Label color** (the small banner above the title): set `- badge:` to `funded` (black), `capstone` (greenish grey),
or `student` (grey), and `- label:` to the words shown, e.g. `- label: Capstone project`.

On the home page, projects show as a grid of small cards. The first 6 are shown, with a "Show all" link for the rest,
and the three type boxes above the grid filter the cards.

**Weekly rotation:** projects with `- pin: yes` (now the Solar Light and Pricing Diamonds projects) always fill the first
spots. All other projects take turns in the remaining 4 spots, in `- order:` sequence: every Monday the window moves on by
4 projects, so every project reaches the first page in turn. A new project joins the rotation automatically; give it the
next `- order:` number. To keep a project on the first page permanently, add `- pin: yes`.

**Add a new project**
1. Open the project file that matches the style you want (see above), select all the text, and copy it.
2. In **content/projects/**, choose **Add file → Create new file**. Name it with a short word, e.g. `retail-pricing.md`.
3. Paste, then change the text. Set `- type:` to `funded`, `group`, or `individual`, and `- order:` to its position on the page (1 = first).
4. Delete any section you don't need (from its `## ` line to the next `## ` line). Sections you can use:
   `Links`, `Numbers`, `Student work`, `Emerging needs and opportunities`, `Long-term vision`, `Student voices`,
   `Outcomes`, `Team`, `Partners`. Any other `## Section` name shows as a simple list.
5. **Commit changes.**

**Add images:** open **projects/** → **Add file → Upload files**, upload into a project folder, then write the path
in the project file, e.g. `- image: projects/retail-pricing/poster.jpg`. Several images: `- images: a.jpg, b.jpg`.

**Attach a PDF (report, poster, slides):** upload it to the project's folder and add it under `## Links`, e.g.
`- Student report (PDF) | projects/retail-pricing/report.pdf`.

---

## 4. Your name, bio, and teaching statement

Open **content/profile.md** → pencil icon → change the text after each colon → **Commit changes**.

---

## 5. Industry news

Claude maintains **content/news.md** weekly. You don't need to do anything.

---

## 6. Diamond Basics (education page)

**diamond-basics.html** is a fixed education page linked from Diamond Market Watch. It does not change with the price updates.
To add a research article, video, or reading, send the link to Claude. Claude checks the exact title, authors or channel, and date on the original page, then adds it to the "Articles and videos" section.

---

## 7. LLM Leaderboard (AI Watch)

The top-10 panel beside the AI Watch introduction is updated every Monday by a scheduled task, from
OpenRouter's weekly leaderboard. To fix it by hand, edit **content/llm-leaderboard.md** (date and 10 rows).

---

## 8. AI startups to watch (AI Watch)

The cards below the AI Watch list come from **content/ai-startups.md**. The easiest way to add one is to ask Claude
with the company's website. To add one by hand, copy the example block in that file and fill in **link**,
**founded** (four-digit year), and **about** (one paragraph, 75 words or fewer: year founded, where, who, and the
product or service). To show a company news item on its card, also fill in **news** (exact headline),
**news_link**, **news_date**, and **news_note** (one short sentence). Companies with the newest founding year show first.

---

## 9. Bay Area AI events (AI Watch)

The "Bay Area AI events" panel (between the AI Watch list and the startup cards) comes from **content/ai-events.md**.
A scheduled task refreshes it every Sunday afternoon with 4 to 6 picks for the coming week. To add an event you
found (for example on SEAMATE), send Claude the event link, or add a line under **## Picks** by hand:
`- YYYY-MM-DD | exact event title | host | city | event link`, and keep the dates inside the **week** line.
The "Where to find more" calendars are under **## Sources** and change only when you ask.

---

## If something goes wrong

- **Red cross in the Actions tab:** click it, then click "build" to see the message.
  The most common causes are a price file whose name doesn't start with a date (`YYYY-MM-DD`)
  or a PDF name in projects.md that doesn't match the uploaded file exactly.
- **Undo a change:** open the file → **History** → choose an earlier version, or ask Claude.
- Everything in this repository is **public**. Only upload files you are happy to share.
