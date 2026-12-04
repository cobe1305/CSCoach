# Next steps

## Current direction

As of December 4, 2026, the immediate priorities are codebase organization,
convenient desktop use, faster processing and independent use by the owner and
two friends. Follow [spec.md](../spec.md) and [AGENTS.md](../AGENTS.md). The coaching
baseline remains the product target; utility assessment is no longer the first task.

The website provides sign-up/sign-in and a small account hub with the desktop
download and account settings. Desktop sign-in uses the same account. Processing,
match data and reviews remain local initially. Browser reviews and online match
synchronization are deferred. These are requirements, not implemented capabilities.

This sequence does not authorize every implementation item at once. No dates,
providers, packaging framework or numerical runtime targets have been agreed.

## Immediate delivery sequence

1. **Organize the entire codebase first.** Inventory active entry points,
   dependencies, tests, experiments and historical material. Map parsing, analysis,
   AI generation, replay capture, storage and interface responsibilities. Establish
   clear structure and development instructions, then make bounded changes supporting
   APP-1 and APP-2. Preserve behavior, unrelated changes and saved evidence; verify
   affected workflows after each slice.
2. **Make everyday desktop use convenient (APP-1).** Cover launch, setup, demo
   loading, analysis selection, saved results and failure recovery through the
   interface. Select packaging and supported operating systems after checking
   dependencies. Routine use must not require command-line commands.
3. **Measure and improve speed alongside usability (PERF-1, PERF-2).** Investigate
   the reported roughly 30-minute all-feature workflow. Measure parsing, capture,
   image analysis, generation, model calls, costs and reuse on representative saved
   matches. Separate first useful output from total completion and fresh runs from
   reused runs. Agree measurable targets, then address the largest bottlenecks with
   comparable before/after checks. Evaluate caching, concurrency and redundant work
   before weakening checks. Show progress and elapsed time; preserve coaching quality.
   Avoid paid analysis for routine verification; scope paid measurements explicitly.
4. **Deliver the account hub and shared authentication (WEB-1, AUTH-1).** Select
   authentication and hosting approaches. Provide landing, sign-up/sign-in, app
   download and account settings; require the same identity in the desktop app.
   Define session, sign-out and recovery behavior. Keep browser coaching and cloud
   match storage outside this initial scope.
5. **Verify independent installations (APP-2).** Exercise account creation,
   desktop sign-in, demo processing, viewing and reopening local reviews, and updates
   on the two friends' computers. Verify use without the owner's machine available.
   Record prerequisites, costs, limitations and remaining gaps.

Completion requires demonstrated workflows, not only a packaged executable,
an account screen or passing unit tests.

## Completed foundation

- [x] Agree on the audience: individual competitive players and coordinated teams.
- [x] Establish review coverage, judgment, context, evidence, counting, training,
  reference, correction and completion rules across all four areas.
- [x] Record the agreed requirements in `spec.md` and working rules in `AGENTS.md`.
- [x] Perform an initial read-only utility assessment using a saved Mirage match.

## Coaching assessment still pending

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

## Coaching implementation after assessment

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
- Verify current opportunity visibility against UX-1; distinguish historical
  collapsed views from newer presentation changes.
- Historical pro examples and photographed setups do not verify the current meta.

## Deferred historical backlog

The ideas below are retained for context, not an active delivery order or approved
product requirements. Their previous single-action coaching, hidden-evidence and
fixed-summary proposals must be reconsidered against `spec.md`. The active
sequence above supersedes older account, landing, performance and
progress proposals. Expanded profiles and visual redesign remain deferred.
Historical implementation claims below have not been freshly verified.

Design and feature reference: [refrag.gg](https://refrag.gg). Their loop is
**play → analyze → learn → practice → play again**, with one short piece of advice
per match and a "next steps" card (watch, train, test it in a match).

### Historical: 1. Design the interface with a dedicated colour scheme

- One palette and one type scale in a single CSS file. Today `style.css`, `chat.css`,
  `feed.css` and `modern.css` each set their own colours (two dark, two light).
- Dark theme, one accent colour, team colours for CT/T, plus colours for good / warning / bad.
- Build the shared parts once: card, stat tile, button, tag, progress bar.
- Copy from Refrag: a match card with map and score, short coach advice, and a
  "Next steps" list.

### Historical: 2. Add a user page

- Player profile: name, avatar, recent matches, current practice goal, practice log,
  and stat trends across matches.
- Most of the data already exists in `output/reviews.sqlite3` (history, goals, practice
  log) and `GET /api/reviews?player=`. What's missing is a page for it.
- Real per-user pages need sign-in first (see `docs/LAUNCH.md`, Step 4). Until then
  the page is per player on the local install.

### Historical: 3. Separate the landing page from the product

- Landing (`cs2story/static/site/`) and app (`/coach`, `index.html`) currently share
  one server, and `/` redirects to the landing page.
- Target: `www.` for the landing page, `app.` for the product (as planned in
  `docs/LAUNCH.md`). Each gets its own layout and nav; the landing page links to the app.
- Remove internal pages from the public site (`hosting-plan.html`, `pricing-workbook.html`).

### Historical: 4. Agent speed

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

### Historical: 5. Progress bars and elapsed time

- Every long task shows a progress bar, the current step and a running timer:
  upload, parsing, review stages, AI writing, replay capture.
- Guided review stages and visual jobs already report status and `completed/total`.
  Parsing and `/api/story` report nothing yet.
- After a task finishes, show how long it took.

### Historical: 6. Shorten all summaries

- Coach advice should read like Refrag's: 2–4 short sentences and one clear action.
- Set hard word limits in the prompts (`presentation.py`, `coach.py`,
  `review_article.py`) and enforce them in code.
- Lead with the takeaway. Hide the evidence, measurements and caveats behind
  "show details".
- Remove repeated disclaimers from the UI text ("this does not prove…", "not a
  guarantee…"); say it once in the FAQ.

### Historical: Also from the audit

- The server picks the AI model, not the browser. Add a spending cap and retry when
  the API is busy.
- Test `demoparser2` 0.42.2; if it reads new demos, drop the Windows-only patched wheel.
- Accounts and owner checks before anyone else uses the app.
- Clean up `output/` automatically; count stats (kills, ADR) in one place.
