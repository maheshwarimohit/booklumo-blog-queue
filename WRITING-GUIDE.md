# Booklumo blog — writing guide

This repository is the article queue for **booklumo.com/blog**. A cron job on the
Booklumo server reads `posts/index.json` every hour and imports any new article
file it lists. Each article stays hidden on the site until its `publish_at` time.

## Schedule

- 7 articles per week: **every day, 12:30:00 IST** (`Asia/Kolkata`).
- A scheduled Claude task writes the coming week's articles every **Sunday** (that Sunday through the following Sunday, filling any missing dates).

## File format

One JSON file per article in `posts/`, named `YYYY-MM-DD-slug.json`:

```json
{
  "title": "Article title (under 70 characters)",
  "slug": "lowercase-words-with-hyphens",
  "excerpt": "One or two sentences shown on the blog list (under 220 characters).",
  "meta_title": "SEO title (under 60 characters)",
  "meta_description": "SEO description (140–160 characters).",
  "publish_at": "2026-12-14 12:30:00",
  "topic": "short topic label, used to avoid repeats",
  "target_keyword": "the keyword from TOPICS.md",
  "content": "<p>Article body as HTML…</p>"
}
```

After adding files, append their file names to the `files` array in
`posts/index.json`. Never remove or rename files already listed: the server
remembers imported file names, and deleting a post in the dashboard is permanent.

### Allowed HTML

`<p> <h2> <h3> <h4> <ul> <ol> <li> <strong> <em> <a href> <blockquote> <table>
<thead> <tbody> <tr> <th> <td> <br> <hr> <code>`. Everything else (attributes,
images, scripts, styles) is stripped on import. Do not repeat the title as an `<h1>`.
Each `<h2>` becomes an entry in the article's "On this page" list.

## Topics and keywords

Pick topics from `TOPICS.md` in order and follow its rules (dates, target keyword, status). Also follow its **Core keywords** section: one natural in-context link to https://booklumo.com/ per article with a varied core-keyword anchor.

## Audience and voice

- Owners and managers of appointment-based service businesses: salons and
  barbers, spas, clinics and therapists, consultants, tutors and coaches,
  fitness trainers, agencies. Mostly small teams (1–15 people).
- International English-speaking audience; use **USD** in examples.
- Plain, practical, warm. Short paragraphs. Concrete steps, checklists,
  example message templates, worked examples with simple arithmetic.
- 800–1,300 words. 4–7 `<h2>` sections. End with a short "Next steps" or
  summary section.

## Accuracy rules (important)

- **No invented statistics, studies, surveys, quotes, customers or testimonials.**
  If a number is illustrative, say so ("for example, if you charge $60…").
- Booklumo features you may mention: an online booking page with its own link
  (booklumo.com/book/your-name), services with prices and durations, a team
  calendar with staff schedules and days off, a dashboard with appointments and
  revenue, customer records, reports, and **automatic reminders**. There is a
  **free plan** — say "Start free", never "free trial".
- Do not claim Booklumo takes deposits or card payments from customers, syncs
  with Google/Outlook calendars, sends SMS/WhatsApp today, or has an app.
- Mention Booklumo naturally once or twice; the article must be useful on its own.
- Close with a one-line call to action linking to
  `https://booklumo.com/register` ("Start free").
- Internal links are welcome: other posts live at `https://booklumo.com/blog/<slug>`.

## Topics already covered

See the `topic` field of every file in `posts/`, plus these older posts:
- How much revenue missed appointments cost (`how-much-revenue-do-missed-appointments-cost`)
- How to stop double bookings (`how-to-stop-double-bookings-forever`)
- Calendly alternatives (`best-calendly-alternatives`)
