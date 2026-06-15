---
name: lp-visit-brief
description: Generate a polished one-page PDF visit brief for hosting an LP, prospective LP, family office, co-investor, or other guest on a multi-stop company/portfolio tour (e.g. an itinerary across a portfolio company, a partner site, and a demo). Produces a FutureX-styled brief with a schedule table, an "About the day" section profiling the host fund and each stop, and a links section — in English or Chinese. Use this skill whenever the user wants to create a "visit brief", "visit agenda", "LP brief", "tour brief", "itinerary brief", or a one-pager for an investor/guest visit, OR mentions hosting someone for a day of company/portfolio visits and needs a document to send them. Trigger even if the user just says "make a brief for [name]'s visit" or "turn this into a visit brief" or pastes an existing agenda to reformat.
---

# LP Visit Brief

Generates a clean, one-page PDF brief for hosting a guest (LP, prospective LP, family office, co-investor, founder, or other visitor) on a day of company/portfolio visits. The brief has a consistent house style: title, date/host line, a schedule table, an "About the day" section that profiles the host fund plus each visit stop, and a links section.

## Output format (fixed house style)

Always produce a **one-page A4 PDF** with this structure, in this order:

1. **Title** — "Visit Brief" or "[Fund] Visit Brief" (or a localized equivalent)
2. **Meta line** — Date · Host
3. **Schedule table** — Time / Activity / Location columns (locations may be in Chinese)
4. **`About the day`** section:
   - **Host fund** ("— your host") — always included
   - **One subsection per stop**, each with a short intro paragraph + bullets, and an optional time/tag label
5. **Links** — source links per stop

Render via the HTML template in `assets/brief_template.html` → headless Chromium → PDF. The template already encodes the house style (FutureX blue `#0b3d66`, Noto Sans CJK for Chinese, schedule table, etc.). Do NOT hand-roll a new layout — fill the template.

## Workflow

### 1. Gather the inputs

Ask the user for these up front (in one consolidated message, not one question at a time). Skip anything already provided in the conversation.

**A. Language** — English or Chinese (中文)? The whole brief renders in the chosen language.

**B. Logistics** — date, host name (the person hosting, e.g. "Tongtong, FutureX Capital"), and the schedule: each row's time, activity, and location. Locations can be bilingual (e.g. a Chinese street address is fine in an otherwise-English brief). Also ask about a meetup time/place if there is one.

**C. The guest** (optional but useful for calibration) — who is the visitor and their relationship (LP, prospective LP, family-office principal, founder, student/family of an LP, etc.). This shapes tone: institutional and metric-rich for a sophisticated LP; warmer and less metric-heavy for, say, a college-age guest. It does NOT need to appear in the brief itself unless the user wants it.

**D. The stops** — for each place on the itinerary, get accurate info one of two ways. Ask the user which they prefer per stop (or for all):
   - **Upload / paste** — the user provides a deck, one-pager, or notes about the place, and you extract the profile from it. This is the most reliable source and should be preferred when available.
   - **Research** — if the user doesn't have material, offer to research the place: web-search the company, fetch its site, and verify key facts (founding year, what it does, scale figures, notable backers). Always confirm fast-changing or promotional numbers (store counts, user counts, "largest/first" claims) rather than asserting them — and tell the user which figures you couldn't independently verify so they can confirm before sending.

The **host fund profile** is reused across briefs — if the user has given it before (or it's in context), reuse it; otherwise ask for or research it once.

### 2. Build each stop profile

For every stop, write:
- A **1–3 sentence intro** — what the place is, founded when, what it does, why it's on the itinerary.
- **2–5 bullets** — concrete specifics (products, scale, traction, notable people/backers, what the guest will see).

Match depth to the guest (from input C). Keep promotional claims attributed/verifiable; flag any number you couldn't confirm.

See `assets/zpilot_example.md` for a worked example stop profile (Z·Pilot) to use as a template for tone and bullet density.

### 3. Fill the template and render

1. Copy `assets/brief_template.html` to the working directory.
2. Replace the placeholder blocks with the real content (title, meta, schedule rows, host + stop sections, links). The template uses clear `<!-- PLACEHOLDER -->` markers.
3. For a **Chinese** brief, translate all section labels and body copy; keep the same layout. The template's CSS already loads CJK fonts, so Chinese renders cleanly.
4. Render to PDF with headless Chromium (see snippet below). Confirm it's **one page** with `pdfinfo`.
5. If it spills to 2 pages: first trim the longest paragraphs / drop any optional tagline lines; only as a last resort apply a small `scale` (0.92–0.95) in the `pdf()` call. Prefer trimming content over shrinking text.

```python
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    b = p.chromium.launch()
    pg = b.new_page()
    pg.goto('file:///home/claude/brief.html')
    pg.pdf(path='/mnt/user-data/outputs/Visit_Brief.pdf',
           format='A4', print_background=True,
           margin={'top':'0','bottom':'0','left':'0','right':'0'})
    b.close()
```

Then verify: `pdfinfo /mnt/user-data/outputs/Visit_Brief.pdf | grep Pages`

### 4. Present and flag

Present the PDF with `present_files`. Then briefly flag any facts the user should confirm before sending (e.g. numbers you couldn't verify, store/user counts that may be stale, an Instagram/social handle). Offer a `.docx` version if they want something editable.

## Accuracy notes

- Never invent figures. If researching, verify and cite; if a number can't be confirmed, say so and let the user supply it.
- Keep one consistent set of numbers across briefs — if the user has an older brief with different figures (e.g. a different store count), flag the discrepancy rather than silently picking one.
- For real named people, get titles/affiliations right (e.g. founder vs. angel investor vs. advisor) — these are the errors a well-connected guest notices.

## Tips

- The brief is a **send-to-guest** document, so keep it clean: no internal prep notes, no "who's tagging along", no strategy. Those belong in a separate internal doc, not here.
- Default to NOT putting the guest's name/relationship in the brief unless asked — many users send the same brief to a guest who already knows who they are.
- Time labels on stop headers (e.g. "— 11:00", "— 15:00 · portfolio") help the reader map sections to the schedule; include them when stops have fixed times.
