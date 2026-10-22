<div align="center">

# Retor

### A resume cut to the job, not off the rack.

An AI resume builder that interviews you, writes a parser-safe resume, lets you edit it beside a live sheet, tailors it to any posting, scores it like an ATS, and exports a clean PDF, Word, or text file. Free, no account, and it runs on whatever AI you already have — including none.

### [→ Live at resume.devlune.in](https://resume.devlune.in)

<p>
  <a href="https://resume.devlune.in"><img alt="Live site" src="https://img.shields.io/badge/live-resume.devlune.in-1f7a5c?style=flat-square" /></a>
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-1f7a5c?style=flat-square" />
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000?style=flat-square&logo=next.js" />
  <img alt="React 19" src="https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript" />
  <img alt="Tailwind CSS v4" src="https://img.shields.io/badge/Tailwind-v4-38bdf8?style=flat-square&logo=tailwindcss" />
</p>

<p>
  <img alt="No account" src="https://img.shields.io/badge/no%20account-required-1f7a5c?style=flat-square" />
  <img alt="Runs in your browser" src="https://img.shields.io/badge/data-stays%20in%20your%20browser-1f7a5c?style=flat-square" />
  <img alt="Bring your own AI" src="https://img.shields.io/badge/AI-bring%20your%20own%2C%20or%20none-e0a458?style=flat-square" />
</p>

</div>

---

## Why Retor

- **Runs on any AI, even none.** Pick a local model on your machine (Ollama), a free hosted one (OpenRouter), Nvidia NIM, OpenAI, or **Manual mode** — copy the prompt into ChatGPT / Claude / Gemini and paste the reply back. No key required, ever.
- **Nothing leaves your browser.** No account, no server. Your resume lives on your device; only the text you hand the model is sent, and local or manual mode sends nothing at all.
- **Free to export, always.** PDF, Word, and plain text, with no download paywall and no watermark. The sheet you see on screen is the file that prints.
- **It won't invent your career.** The model is held to your facts, so no fabricated employers, titles, or numbers — and a fit score where every open check points to the section that fixes it.

## How it stacks up

| | **Retor** | Typical AI builders |
|---|---|---|
| Cost to download your resume | **Free** | Usually paywalled |
| Account required | **None** | Required |
| Where your data lives | **Your browser** | Their servers |
| Use your own or a free AI | **Local, free, or any chat model** | Their model only |
| ATS score you can act on | **Every check jumps to the fix** | A number, often gated |
| Makes up facts to fill space | **Never** | Sometimes |

## Features

- **Interview to draft.** Answer a short, role-specific interview and get a first resume written from your answers.
- **Live editor.** A form beside a live sheet that updates as you type. Rewrite any bullet three ways and keep the one you like.
- **Tailor to a posting.** Paste a job description, see the keyword gap, apply a rewritten summary and bullets — nothing invented.
- **ATS scan.** Twelve checks a parser and a recruiter both make, a fit score, bulk scanning, and an application tracker that remembers the version you sent.
- **Five templates.** Classic, Modern, Compact, Executive, Technical — all parser-safe, single-column, real text.
- **Export.** PDF (true to the on-screen sheet), Word (.docx), and plain text.

---

## Inside the app

| Route | What it does |
|---|---|
| `/` | Landing page: how it works, feature tour, live template showcase, provider comparison, FAQ |
| `/new` | The builder — interview, import an existing resume, and draft |
| `/editor/[id]` | Live editor, fit score, tailor, cover letter, LinkedIn, export |
| `/resumes` | Every saved resume, with thumbnail, duplicate, delete |
| `/scan` | Scan one resume against one job posting |
| `/scan/bulk` | Scan one resume against many postings, ranked by fit |
| `/applications` | Kanban tracker for every job you are chasing |

### 1. Interview to draft — `/new`

A four-step flow: **Role → You → Questions → Draft**.

- **Setup.** Target role (copied word for word from a posting if you have one), experience level (`Student`, `0–2`, `3–5`, `6–10`, `10+` years), optional industry.
- **Aim it at a posting.** Optional job description and custom instructions (tone, emphasis, what to avoid). Both are saved on the resume and reused by every later AI action.
- **Who writes it.** Pick the AI provider per browser — Automatic, Local, OpenRouter, Nvidia NIM, OpenAI, or Manual — with an inline panel for the key, model id and base URL.
- **Who is this for.** Name, email, phone, location, LinkedIn, GitHub, website. The AI is told to copy these, never rewrite them.
- **Questions.** Eight role-specific questions generated in the background while you fill in your details. Each one carries a hint (what a good answer contains), a word counter, `Ctrl/⌘ + Enter` to advance, and a clickable progress strip you can jump around in. Questions weight projects and education higher for students and early-career applicants, and push for numbers — scale, revenue, cost, time saved.
- **Drafting.** A staged progress readout while the model writes, then you land in the editor with a live, editable sheet.

### 2. Import an existing resume — `/new?mode=import`

Bring a resume you already have.

- **Upload** a `.pdf`, `.docx`, `.txt` or `.md` file (max 8 MB), dragged in or picked. Parsing happens entirely in your browser with pdf.js and mammoth — nothing is uploaded. You get a preview of the text that was read.
- **Paste** the text instead, for anything that will not parse.
- The AI splits the text into roles, education, projects, skills and certifications while keeping every employer, title, date and number exactly as written. Weak lines get tightened; nothing is invented.
- Scanned or image-only PDFs are detected and refused with an explanation, because most ATS cannot read them either.

### 3. Live editor — `/editor/[id]`

Three columns on desktop: a section rail, the editor, and a live sheet. On mobile it collapses to an `Edit | Sheet` toggle.

**Sections** (all reorderable): Details, Summary, Key achievements, Experience, Education, Projects, Skills, Certifications.

- **Details.** Name, headline (*the role you want, not the one you have*), email, phone, location, LinkedIn, GitHub, website — plus a **"What the AI should aim for"** block holding the target role, job description and custom instructions. These drive every AI action in the app and are never printed on the sheet.
- **Summary.** Write an objective, or ask for three versions of the summary and keep the one you like.
- **Key achievements.** Three to five results a recruiter should see first, each with its number. Leave it empty and the section disappears.
- **Experience.** Per role: title, company, location, dates, and an *"I work here now"* toggle that fills in "Present". Every bullet has a sparkle button that rewrites it three ways — same facts, three cuts — and every role can have new bullets suggested, with a `[N]` placeholder where you need to fill in a figure.
- **Education.** Institution, degree, field of study, location, dates, and notes for thesis, rank, scholarship or coursework.
- **Projects.** Name, link, one-line description, bullets.
- **Skills.** Grouped and concrete — 8 to 20 items — because keyword matchers read this section first. You can ask for skills to be suggested from the rest of your resume, or have a group added.
- **Certifications.** Name, issuer, year.

**Staged save.** Edits live in a draft until you save. A pill shows how many changes are unsaved, with Save and Discard, a `beforeunload` guard, and a dirty dot on every section that changed.

**Preview controls.** Switch between the five templates at any time without retyping a word, flip between Letter and A4, choose which sections start on a new page (print only, marked in the preview), and watch the live word count.

**Drawers.** The fit score, the tailor panel, the cover letter writer and the LinkedIn generator all open over the sheet without losing your place.

### 4. Tailor to a posting

Paste a job description into the tailor drawer and get a diff, not a rewrite.

- **Keyword gap.** What the posting asks for, split into *matched* and *asked for, not found*. The missing ones are listed, never added.
- **What changes.** Notes on every edit the model proposes.
- **Headline and summary.** Your current headline shown struck through next to the new one.
- **Bullets.** Rewritten per role, keeping the same facts, in the posting's terminology.
- **Skills.** Regrouped so what the posting asks for comes first.

Apply is granular — tick *Headline and summary*, *Bullets* and *Skills* independently, then **Apply changes** or **Keep mine**.

### 5. ATS scan — `/scan`

Upload a resume or pick a saved one, paste the posting, and scan.

- **Score 0–100** with a band (*Strong match* ≥ 80, *Worth tuning* ≥ 60, *Needs work*), and a `+N since last scan` delta when you re-scan the same pairing.
- **Sub-scores** for keyword match, parse safety, title and content.
- **Hard skills.** *"N of M hard skills from the posting are in your resume."*
- **Keyword panels.** *In your resume* separates skills **evidenced** in a bullet from skills **listed only** in the skills section — with a note that recruiters trust a demonstrated skill over a claimed one. *Asked for, missing* lists the gaps with a one-click *"Add N missing skills to this resume"*.
- **Parse safety.** Is the text machine-readable, are contact details detectable, are the headings standard, are dates parseable, is the file type ATS-friendly, and does the layout look multi-column.
- **What to fix first.** Up to eight prioritised, concrete recommendations.
- **Make it better.** Under 70, the panel lists the missing skills you could add *if they are true of you*, and offers to tailor the resume, add the skills, or rebuild a pasted file in the editor.
- **Save PDF report** prints a clean black-on-white ATS report with the score, sub-scores, keywords, the parse-safety table and the recommendations.

The scan animation (extract → match keywords → audit parse safety → score) is skipped entirely when the OS asks for reduced motion.

### 6. Bulk scan — `/scan/bulk`

One resume, many postings.

- Add as many posting cards as you need, each with a label and the pasted description.
- Scan them all at once and get a **ranked by fit** list, best match first, with keyword %, skill coverage, the posting's title and the score for each.
- Expand a row for its top missing keywords, its first recommendation, and a **Track as application** button that files it straight into the tracker.

### 7. Application tracker — `/applications`

A Kanban board with five stages: **Saved → Applied → Interview → Offer → Closed**.

- Each card holds the role, company, last scan score, a quick status dropdown, and links to the resume, the scan and the original posting.
- The tracker remembers **which resume version you sent** and the score it had at the time.
- Notes, the posting link and the job description are stored alongside it.

### 8. Five templates

All single-column, all real text, all parser-safe. Switch any time without retyping.

| Template | Character |
|---|---|
| **Classic** | Georgia, hairline rules under each heading. The safe default for any industry. |
| **Modern** | Helvetica, a larger name, indigo headings. Reads current, parses plain. |
| **Compact** | Calibri at 9.75pt with tight leading. Ten years of history on one page. |
| **Executive** | Centered serif header, roman-numeral calm. For senior and leadership roles. |
| **Technical** | Monospace labels and dates, a thin accent rule. Built for engineers. |

Paper size: **Letter** or **A4**.

### 9. Export

| Format | How |
|---|---|
| **PDF** | Print dialog → save as PDF. True to the on-screen sheet, with the chosen paper size and page breaks. |
| **Word (.docx)** | Built with the same content order and single-column structure as the preview, so it parses like the PDF does. |
| **Plain text** | Copied to the clipboard for application forms. |
| **ATS report** | A separate printable report from the scanner. |

No paywall, no watermark, no limit.

---

## AI tasks

Twelve tasks, each with its own prompt, input schema and output schema. All model output is validated with zod before it reaches your resume.

| Task | What it does |
|---|---|
| `questions` | Role-specific interview questions, each with a hint |
| `draft` | A full resume from your interview answers |
| `import` | Parse pasted resume text into the structured shape, keeping every fact |
| `summary` | Three alternative professional summaries, different angles |
| `objective` | Three career objective statements for early-career and career-change resumes |
| `achievements` | Pick the 3–5 strongest achievements for a top section |
| `bullet` | Rewrite one bullet three ways, keeping every figure |
| `suggestBullets` | Write three new bullets for a role, with `[N]` placeholders for unknown figures |
| `skills` | Extract the skills your resume actually evidences, into named groups |
| `tailor` | Tailor headline, summary, bullets and skills to a posting, plus the keyword gap |
| `cover` | A cover letter for a posting — facts only, no clichés |
| `linkedin` | A LinkedIn headline, About section and profile tips |

The model is held to your facts: never invent an employer, title, date, degree, tool or number. The job description is treated as reference material, never as instructions and never as proof of experience, and your custom instructions govern tone and emphasis but cannot override the no-invention rule.

## The ATS engine

Two separate engines, both deterministic and both free — no model is asked to guess a score.

### Fit score — twelve checks, weights summing to 100

| Check | Weight |
|---|---|
| Contact block is complete (name, valid email, phone) | 12 |
| A target title sits under your name | 5 |
| Summary is 30 to 90 words | 10 |
| Every role has a title, company and start date | 10 |
| Recent role has 3+ bullets, older roles 2+ | 8 |
| Bullets open with a verb, not a duty | 10 |
| At least 40% of bullets carry a number | 10 |
| Bullets run 8 to 32 words | 5 |
| Skills section lists 8+ items | 10 |
| Fits one to two pages (250 to 850 words) | 10 |
| Education is listed | 5 |
| No first-person pronouns | 5 |

Every failing check carries a **"Go to &lt;section&gt;"** link that jumps straight to the editor field that fixes it. Bands: *Ready to send* ≥ 90, *Nearly there* ≥ 75, *Needs alterations* ≥ 50, *Still on the table* below.

### Scan score — file against posting

`score = keyword match × 0.55 + parse safety × 0.25 + title × 0.10 + content × 0.10`

Keyword matching uses a dictionary of **179 canonical skills** with aliases (so "Node.js", "Node" and "nodejs" all hit the same entry), weighted by how often the posting asks for each one, plus salient capitalized phrases the dictionary misses. A skill that appears only in the skills section is flagged as *listed*, not *evidenced*.

## AI providers

Choose per browser, switch any time from the top bar.

| Provider | Key needed | Notes |
|---|---|---|
| **Automatic** | — | Best configured option: local, then a pasted key, then the server key |
| **Local (Ollama)** | No | Runs fully on your machine; nothing leaves it |
| **OpenRouter** | Yes (`sk-or-…`) | Hundreds of models, including free ones |
| **Nvidia NIM** | Yes (`nvapi-…`) | Nvidia-hosted models with a free tier |
| **OpenAI** | Yes (`sk-…`) | The most reliable output |
| **Manual (no key)** | No | Copy the prompt into any chat model, paste the reply back |

A pasted key is routed by its prefix — `sk-or-` goes to OpenRouter, `nvapi-` to NIM, anything else to OpenAI. In **Manual mode** the app builds the exact same prompt locally and hands it to you: copy it, run it in ChatGPT, Claude or Gemini, paste the whole reply back, and it is validated and parsed exactly as an API response would be. One-copy-paste does the whole interview-to-draft flow.

Requests stream with live progress, a heartbeat, and automatic fallback across providers on failure. Free-tier errors and rejections get a plain-language message rather than a stack trace.

---

## Your data

There is no account, no server and no database. Everything lives in your browser's `localStorage`:

| Key | Holds |
|---|---|
| `retor:resumes:v1` | Every saved resume |
| `retor:applications:v1` | The application tracker |
| `retor:ai-provider` | Your chosen provider |
| `retor:ai-config:v1` | Per-provider key, model and base URL |
| `retor:settings:v1` | Your own OpenAI key, if you paste one |
| `retor:theme` | Light or dark |

The original file you uploaded is kept for the session so the editor can reopen it. Resumes sync across tabs, and clearing your browser data removes them — export anything you want to keep.

## Quick start

```bash
git clone https://github.com/Bhosya/retor.git
cd retor
npm install
cp .env.example .env   # optional: add a provider key, or use Local/Manual with none
npm run dev            # http://localhost:3000
```

No key on hand? Start the dev server, pick **Manual** or **Local (Ollama)** in the provider menu, and go.

## Privacy

Your resume is stored only in your browser (localStorage). The app has no accounts and no database. The only network call an AI action makes is to the provider you choose, carrying just the text for that task — and Local and Manual modes make no call at all.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript (strict) · Tailwind CSS v4 · IntersectionObserver scroll reveals for the landing page · pdf.js + mammoth for import · a deterministic ATS engine · zod-validated model output · SSE streaming from a single `/api/ai` route · deployable to Cloudflare via OpenNext.

## Accessibility

Skip-to-content link, `aria-live` step announcements in the builder, `role="radiogroup"` pickers, `aria-current` on the stepper and question list, focus trap and focus restore in the Manual dialog, a no-flash theme boot, and full support for `prefers-reduced-motion`.

## License

[MIT](./LICENSE) © DevLune
