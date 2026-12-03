# Next steps

## Current direction

As of December 3, 2026, establish the product baseline in [spec.md](../spec.md)
and follow [AGENTS.md](../AGENTS.md). The earlier design-first and player-profile
milestones are superseded. The current application has not yet been verified
against the agreed specification.

The sequence below organizes the next work. It does not mark application features
as implemented or authorize every backlog item at once. No dates are assigned.

## Completed foundation

- [x] Agree on the audience: individual competitive players and coordinated teams.
- [x] Establish review coverage, judgment, context, evidence, counting, training,
  reference, correction and completion rules across all four areas.
- [x] Record the agreed requirements in `spec.md` and working rules in `AGENTS.md`.
- [x] Perform an initial read-only utility assessment using a saved Mirage match.

## Next assessment

1. Map current behavior to specification requirement IDs. Record whether each is
   met, partial, missing or unverified, with code and saved-output evidence.
   Distinguish historical reports from current behavior.
2. Begin with utility: inspect the saved round 2 opening Window smoke and round 4
   held-utility fight against UTL-1 through UTL-4, CTX-1 through CTX-3 and FND-1.
   These examples exercise positive feedback and possible missed opportunities.
3. Establish which data and replay evidence are available, which need extraction
   or analysis, and which are genuinely unavailable. Check effect attribution,
   safe alternatives and player knowledge before assigning tactical verdicts.
4. Extend the assessment to movement, aim and gamesense. Check coverage of team
   coordination and relationships between categories, rather than assessing only
   isolated mechanics.
5. Define incident and opportunity counting rules for each finding type before
   implementing counts. Establish how repeated or linked findings are deduplicated.

## Implementation after assessment

Choose a bounded gap from the assessment and connect its acceptance checks to
specification IDs and real-match examples. Implement and verify that slice before
expanding scope. A complete review must meet DONE-1 through DONE-3; a partial
feature must expose its incomplete coverage.

Prioritize trustworthy findings and visible supporting gameplay together. The
closing summary must list problems, distinct occurrence counts and targeted
training without hiding the full analysis. Do not reduce the baseline to one
practice focus or three findings.

## Initial utility findings to verify

- Held-grenade flags currently identify candidates, not proven missed opportunities.
- Sequence-level effects do not reliably attribute every effect to one release.
- Setup/release pictures do not establish later landing coverage or follow-up.
- Missed-opportunity analysis is collapsed beneath the throw-comparison view.
- Historical pro examples and photographed setups do not verify the current meta.

## Deferred historical backlog

The ideas below are retained for context, not an active delivery order or approved
product requirements. Their previous single-action coaching, hidden-evidence and
fixed-summary proposals must be reconsidered against `spec.md`. Design, profiles,
landing separation, performance and progress work can be scoped when needed for
an agreed milestone; they do not replace establishing the coaching baseline.

Design and feature reference: [refrag.gg](https://refrag.gg). Their loop is
**play → analyze → learn → practice → play again**, with one short piece of advice
per match and a "next steps" card (watch, train, test it in a match).

## 1. Design the interface with a dedicated colour scheme

- One palette and one type scale in a single CSS file. Today `style.css`, `chat.css`,
  `feed.css` and `modern.css` each set their own colours (two dark, two light).
- Dark theme, one accent colour, team colours for CT/T, plus colours for good / warning / bad.
- Build the shared parts once: card, stat tile, button, tag, progress bar.
- Copy from Refrag: a match card with map and score, short coach advice, and a
  "Next steps" list.

## 2. Add a user page

- Player profile: name, avatar, recent matches, current practice goal, practice log,
  and stat trends across matches.
- Most of the data already exists in `output/reviews.sqlite3` (history, goals, practice
  log) and `GET /api/reviews?player=`. What's missing is a page for it.
- Real per-user pages need sign-in first (see `docs/LAUNCH.md`, Step 4). Until then
  the page is per player on the local install.

## 3. Separate the landing page from the product

- Landing (`cs2story/static/site/`) and app (`/coach`, `index.html`) currently share
  one server, and `/` redirects to the landing page.
- Target: `www.` for the landing page, `app.` for the product (as planned in
  `docs/LAUNCH.md`). Each gets its own layout and nav; the landing page links to the app.
- Remove internal pages from the public site (`hosting-plan.html`, `pricing-workbook.html`).

## 4. Agent speed

- Each AI section is write → AI review → fix, up to 3 rounds. A whole-match article
  takes about 7 calls at best and 30+ at worst.
- Ideas:
  - fewer review rounds;
  - lower reasoning effort for review;
  - smaller evidence packets;
  - run sections in parallel (`CS2_GENERATION_WORKERS`);
  - reuse saved results.
- Make `/api/story` a background job like the guided review, so the page doesn't wait
  minutes on one request.
- Visual review sends about 4 images per frame (full frame plus crop, read twice).
  Cut that to one reading.
- Measure first: log time and tokens per stage (`model_requests` already records this).

## 5. Progress bars and elapsed time

- Every long task shows a progress bar, the current step and a running timer:
  upload, parsing, review stages, AI writing, replay capture.
- Guided review stages and visual jobs already report status and `completed/total`.
  Parsing and `/api/story` report nothing yet.
- After a task finishes, show how long it took.

## 6. Shorten all summaries

- Coach advice should read like Refrag's: 2–4 short sentences and one clear action.
- Set hard word limits in the prompts (`presentation.py`, `coach.py`,
  `review_article.py`) and enforce them in code.
- Lead with the takeaway. Hide the evidence, measurements and caveats behind
  "show details".
- Remove repeated disclaimers from the UI text ("this does not prove…", "not a
  guarantee…"); say it once in the FAQ.

## Also from the audit

- The server picks the AI model, not the browser. Add a spending cap and retry when
  the API is busy.
- Test `demoparser2` 0.42.2; if it reads new demos, drop the Windows-only patched wheel.
- Accounts and owner checks before anyone else uses the app.
- Clean up `output/` automatically; count stats (kills, ADR) in one place.
