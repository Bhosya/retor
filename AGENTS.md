# AGENTS.md

## What this project is

This project is **Retor**, an AI resume builder made with Next.js 16.

In short: users do not need an account, their data stays in their browser (`localStorage`), and the AI can use a provider of their choice — or no API key at all (Manual or Local mode).

## User flow (the journey through the app)

**1. Landing page (`/`)**
Visitors choose one of two paths: *"Build my resume"* → `/new`, or *"Improve my old resume"* → `/new?mode=import`.

**2. Build a resume from an interview (`/new`)** — four steps:
- **Role** — enter the target role, experience level (`Student`, `0–2`, `3–5`, `6–10`, `10+`), optional industry, plus a job description and custom instructions (for example, tone or language). The AI provider is chosen from the menu in the header.
- **You** — contact details (name, email, phone, location, LinkedIn, GitHub, website). The AI is told to copy these exactly and never make them up.
- **Questions** — 8 role-specific questions generated in the background while the user fills in their details. Each question has a hint, a word counter, a clickable progress strip, and `Ctrl/⌘ + Enter` to move to the next one.
- **Drafting** — the AI writes the first draft with staged progress (streaming), then opens the editor automatically.

**3. Alternative: import an old resume (`/new?mode=import`)**
Upload `.pdf`, `.docx`, `.txt` or `.md` (max 8 MB, drag and drop supported), or paste text instead. PDF and Word parsing happens **in the browser** (pdf.js + mammoth). The AI then splits the text into experience, education, projects, skills and certifications while keeping the facts intact. Scanned or image-only PDFs are rejected with an explanation.

**4. Live editor (`/editor/[id]`)**
Three columns on desktop: section rail → edit form → live sheet that updates as you type (on mobile it becomes an `Edit | Sheet` toggle).
- Eight sections can be reordered: Details, Summary, Key achievements, Experience, Education, Projects, Skills, Certifications.
- Every bullet can be rewritten in three ways, and new bullets can be suggested with a `[N]` placeholder for a number the user still needs to fill in.
- **Staged save**: changes stay in a draft until saved. There is a counter of unsaved changes, Save/Discard buttons, a dot on each changed section, and a guard before closing the tab.
- Preview controls: switch between five templates at any time, choose Letter or A4 paper, set which sections start on a new printed page, and see the live word count.
- Four drawers open over the sheet: **Fit**, **Tailor**, **Cover letter** and **LinkedIn**.

**5. Tailor to a job posting**
Paste a job description to see the *keyword gap* (matched vs. missing), notes on every proposed change, a suggested headline and summary (old version struck through), rewritten bullets per role, and regrouped skills. The user checks which parts to apply (Headline & summary / Bullets / Skills), then clicks *Apply changes* or *Keep mine*. No facts are invented.

**6. ATS scan (`/scan`)**
Upload a resume or pick a saved one, paste the job posting, and get a score from 0–100 with sub-scores (keyword match, parse safety, title, content), hard-skill coverage, panels showing skills **evidenced** in a bullet vs. **listed only** in the skills section, missing keywords (which can be added to the resume *if they are true for the user*), parse-safety checks, and up to eight prioritised recommendations. The animation respects `prefers-reduced-motion`. There is also a `+N since last scan` delta, a printable PDF report, and buttons to tailor, rebuild, or track the application.

**7. Bulk scan (`/scan/bulk`)**
One resume against many job postings at once. Results are ranked by score, highest first. Each row can be expanded to see missing keywords and be tracked as an application.

**8. Application tracker (`/applications`)**
A Kanban board with five columns: **Saved → Applied → Interview → Offer → Closed**. Each card stores the role, company, last scan score, links to the resume/scan/posting, notes, and **the exact resume version that was sent**.

**9. Manage and export (`/resumes`, editor)**
A list of saved resumes with thumbnails, duplicate and delete actions. Exports: **PDF** through the print dialog (exactly like the preview), **Word `.docx`**, **plain text** to the clipboard, and a separate ATS report. Everything is free and has no watermark.

## Main features

| Area | What it includes |
|---|---|
| **AI engine** | 12 tasks, each with its own prompt and zod validation: `questions`, `draft`, `import`, `summary`, `objective`, `achievements`, `bullet`, `suggestBullets`, `skills`, `tailor`, `cover`, `linkedin` |
| **Bring your own AI** | Automatic, Local/Ollama, OpenRouter, Nvidia NIM, OpenAI, Manual (copy the prompt into ChatGPT/Claude/Gemini and paste the reply back). Automatic fallback between providers and SSE streaming |
| **Two deterministic scoring engines** | *Fit score*: 12 checks (weights add up to 100), each with a "Go to section" link; *Scan score*: `keyword × 0.55 + parse × 0.25 + title × 0.10 + content × 0.10`, using a dictionary of 179 skills with aliases |
| **Five templates** | Classic, Modern, Compact, Executive, Technical — all single-column and easy for parsers to read |
| **Privacy and data** | No account, server or database; everything is in `localStorage` (`retor:resumes:v1`, `retor:applications:v1`, etc.) and syncs between tabs |
| **Other** | Light/dark theme, accessibility (skip link, `aria-live`, focus trap, reduced motion), deployable to Cloudflare via OpenNext |
