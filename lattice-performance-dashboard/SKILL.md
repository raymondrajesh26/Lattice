---
name: lattice-performance-dashboard
description: Build an interactive HTML dashboard, styled like the Lattice HR performance platform, from performance review, goals/OKR, and peer/manager feedback data the user uploads or pastes — most commonly exported Lattice review PDFs (full-cycle performance assessments and 360°/manager-behavior reviews) plus feedback entries pasted one at a time, but also CSV/Excel exports or pasted tables. Use this skill whenever the user mentions "Lattice", performance review dashboards, goals/OKR dashboards, employee performance data, 360° or manager-behavior reviews, peer feedback, engagement/review score summaries, or asks to visualize HR performance data — even if they don't say "dashboard" explicitly. Also trigger if the user uploads a PDF performance review, a Lattice export file, pastes feedback entries (from/to, question, response, tags, date, visibility), or pastes a table with columns like employee, goal, status, progress, review score, or rating.
---

# Lattice-Style Performance Dashboard

Turns performance review, goals/OKR, and peer/manager feedback data into a polished, interactive HTML dashboard visually inspired by Lattice's own UI: clean summary cards up top, clear status colors, rounded cards, generous whitespace.

## Before writing any code

Always view `/mnt/skills/public/frontend-design/SKILL.md` first for styling guidance (typography, spacing, color use) — apply it on top of the Lattice-specific palette below, don't skip it just because this skill has its own visual notes.

## Step 1: Get the data

The most common real-world input is **exported Lattice PDF review documents** (a full-cycle performance assessment, or a standalone 360°/manager review), one PDF per review cycle. Also handle CSV/Excel exports and pasted tables when the user brings those instead.

- **PDF review exports** (most common): each PDF covers one review cycle for one person and typically contains some subset of: a manager summary, a self-review, quarterly goal ratings from both self and manager, individual goal ratings for a specific quarter, numeric competency ratings (self vs. manager averages), and/or a 360°-style manager-behavior review with averaged scores across behavior categories, strengths, growth areas, and priority actions. Read each PDF fully and extract every rating, remark, and score verbatim from the numbers given — don't estimate a rating from surrounding prose when an explicit number exists.
- **CSV/Excel export**: read directly (pandas for xlsx/csv).
- **Pasted table/text**: parse whatever tabular or list-like structure they paste directly in chat.

If no data has been provided yet, ask the user to upload or paste it rather than inventing sample data — this is a real dashboard for real data, not a mockup, unless the user explicitly asks for a demo/sample first. When multiple PDFs are uploaded across different cycles/years, treat each as its own reviewable document and also roll them up into the Overview trend.

### Expected fields (map loosely, don't require exact names)

**Full-cycle / quarterly performance review data (from PDF or table):**
- Employee name and title, manager name and title
- Manager summary remarks and self-review remarks
- Per-quarter (or per-period) ratings, both self and manager, on whatever numeric scale the source uses (state the scale, e.g., "/10")
- Individual goal-level ratings for a given period (goal title, self rating, manager rating)
- Competency ratings (list of competency names with self and/or manager scores), and their averages
- Acknowledgement date

**360° / manager-behavior review data (from PDF or table):**
- List of behavior categories with averaged scores
- Strengths (label + description)
- Areas to accelerate / growth areas (label + description)
- Key priority actions (ordered list)
- A single "biggest growth area" callout, if present

**Goals/OKRs data (if supplied separately, e.g. via CSV):**
- Employee / owner name, goal title, status, progress, due date/cycle, team (optional)

**Peer/manager feedback data (e.g. pasted from a Lattice feedback feed, one at a time or in bulk):**
- From (author) and To (recipient(s) — may be a single person or "+N others")
- Prompting question, if the feedback was given in response to one (often a manager's growth/development question)
- The feedback text itself (may be prose or a bullet list)
- Associated value/competency tags, if listed
- Date given
- Visibility level (e.g., Public, Private, Private + manager)

The user may paste feedback entries one at a time over several messages rather than all at once — append each new one to the existing Feedbacks tab rather than waiting for a batch, and keep the running entry/visibility counts in the summary cards up to date as new ones arrive.

If key figures are missing or ambiguous, ask the user a single clarifying question rather than guessing silently — e.g., which score represents self vs. manager.

## Step 2: Compute the summary metrics

Top-of-dashboard summary cards should always include, when the underlying data supports them:

- **Latest overall rating(s)** — e.g., manager competency average and self competency average from the most recent full-cycle review, each with its scale stated (e.g., "/10")
- **Latest 360°/behavior average**, if a manager-behavior review is present
- **Goals On Track / At Risk / Completed**, when goals/OKR data is present
- **Number of reviews on file** — count of distinct review documents/cycles ingested
- **Feedback entry counts**, when feedback data is present — total entries, and a breakdown by visibility (e.g., Public vs. Private/Private + manager)

Compute these precisely from the data (average the actual numbers given) — never round or approximate figures like "roughly 80%" when the exact number is knowable from the dataset.

## Step 3: Build the dashboard

Use a multi-tab structure (add tabs as the data calls for them):

1. **Overview tab**:
   - Summary cards row — the metrics from Step 2.
   - A trend chart of quarterly/period ratings (self vs. manager) if the data spans multiple periods.
   - A goal-by-goal or competency-by-competency comparison chart (self vs. manager) for the latest cycle.
   - A behavior-score chart (horizontal bar works well) if a 360°/manager review is present.
2. **Performance Assessment tab** — one expandable card per source document/review cycle, each showing:
   - Header: review title, reviewer/manager name, cycle, acknowledgement date.
   - Quarterly or period rating table (self vs. manager).
   - Individual goal ratings table, if present.
   - Competency ratings with self/manager averages, plus manager and self remarks in their own words (paraphrased/summarized, not verbatim copy of long passages).
   - For 360°/behavior reviews: the behavior-score table, strengths list, growth-areas list, priority actions, and any "biggest growth area" callout.
   - Keep each document's data separated and clearly attributed — never blend numbers from two different review cycles into one figure without labeling which cycle each came from.
3. **Feedbacks tab** — a reverse-chronological feed of feedback entries whenever feedback data is present, each entry as its own card showing:
   - From → To (with initials avatar for the author), visibility badge (color-coded, e.g., green for Public, purple/red for Private variants), and date.
   - The prompting question in a distinct, muted style if one was given.
   - The feedback body — preserve bullet-list feedback as a list rather than flattening it to prose, and prose feedback as paragraph(s). This is the user's own private data they've pasted, not third-party published content, so reproduce it faithfully rather than aggressively paraphrasing.
   - Value/competency tags as small pill chips, if given.
   - A filter bar (e.g., All / Public / Private) above the feed, plus summary cards for total entries and the visibility breakdown.
   - Since feedback is often pasted one entry at a time across multiple messages, design this tab to be easy to append to incrementally — add each new entry to the feed and refresh the summary counts, rather than requiring the full set up front.
4. Optional: a Goals/OKRs tab if separate goals data (e.g., a CSV export) is supplied alongside the review documents.

### Visual style (Lattice-inspired)

- Palette: deep purple/indigo primary accent (`#6C4CE0`-ish range), soft neutral backgrounds (off-white/light gray `#F7F7FA`), status colors: green for On Track/Completed, amber/yellow for At Risk, red for Behind/Off Track.
- Cards: white background, subtle shadow, rounded corners (~12-16px radius), clear label + large metric number pairing.
- Typography: clean sans-serif, bold large numbers on summary cards, medium-weight section headers.
- Keep it data-dense but uncluttered — this is a working dashboard, not a marketing page.

### Build as a single self-contained HTML file

- Use Chart.js via CDN (`https://cdnjs.cloudflare.com`) for charts (donut/bar/line).
- No backend calls — all data embedded directly in the HTML/JS at generation time.
- Make tables sortable/filterable with plain JS where useful (e.g., filter goals by status or team).
- Save to `/mnt/user-data/outputs/` and present it with `present_files` — don't just describe the dashboard in text.

## Step 4: Confirm scope with the user if data spans multiple periods

If the data includes multiple review cycles or goal periods, ask (or infer from an explicit request) whether the user wants a single-snapshot dashboard or a trend view across periods — default to trend view when 2+ periods are present, since that's usually more useful.

## Notes

- Never fabricate employee data, scores, or names not present in the input.
- If the pasted/uploaded data is clearly incomplete (e.g., only goals, no reviews, or vice versa), build the dashboard for what's available and note what's missing rather than blocking on it.
