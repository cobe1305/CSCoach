# CS2 Narrative product specification

Coaching baseline agreed December 3, 2026; delivery direction updated December 4,
2026. This document defines required product behavior;
it does not claim that the existing application already meets these requirements.
`AGENTS.md` governs project work. `docs/next-step.md` tracks delivery and gaps.

## Product purpose and audience

Help individual competitive players and coordinated teams understand their
strengths, shortcomings and missed opportunities across movement, aim, utility
and gamesense. Explain findings through gameplay evidence and provide actionable
ways to improve. Distinguish individual execution, individual decisions and team
coordination, including cases where good individual execution has poor follow-up.

The baseline is a thorough, understandable match review. It is not limited to
one practice recommendation or three findings. Existing feature limits do not
define the product requirements.

## Desktop delivery, accounts and performance

**APP-1:** The primary product is a desktop application. Routine launch, demo
loading, analysis, review viewing and reopening results must work through the
interface without command-line commands, with actionable setup and failure guidance.

**APP-2:** Initially support the owner and two friends using independent desktop
installations on their own computers, without depending on the owner's machine.
Processing and gameplay capture run locally; match data and reviews remain local
initially. Supported operating systems and packaging technology remain open.

**WEB-1:** The browser website provides a landing page, sign-up/sign-in and a small
personal account hub containing the desktop download and account settings.
Browser reviews, training dashboards and online match synchronization are deferred.

**AUTH-1:** Desktop use requires sign-in with the same account created on the
website. Both surfaces share account identity. Authentication provider, session
handling and account-setting details remain to be selected. Accounts do not imply
cloud storage of match data.

**PERF-1:** Reduce processing time and time to the first useful result. The user
reports roughly 30 minutes for all features, which is not an acceptable target
experience. Measure representative workflows and stage timings before agreeing
numerical targets. Distinguish fresh runs from reused results and preserve coaching
integrity and required evidence when improving speed.

**PERF-2:** Long-running work shows its current stage, meaningful progress and
elapsed time. Completed results remain accessible without unnecessary reprocessing.
Progress indicators alone do not satisfy PERF-1.

## Review coverage

**COV-1:** Every review accounts for all four areas:

| Area | Required assessment scope |
| --- | --- |
| Movement | Positioning and movement execution in the situation, including how movement affects exposure and engagements. |
| Aim | Pre-aim, crosshair placement and engagement execution, interpreted alongside movement and tactical circumstances. |
| Utility | Thrown utility, missed opportunities to use available utility, and appropriate decisions to retain it. |
| Gamesense | Information use, timings, angles, positioning, trades, rotations, numerical advantages, clutch decisions and team coordination. |

**COV-2:** Within each area, identify supported strengths, mistakes and missed
opportunities. State where evidence is insufficient. Do not manufacture findings
to fill a category. Distinguish an area with no supported issue from an area that
has not been analyzed.

## Evidence and judgment

**JDG-1:** Every finding uses one of these judgment categories:

- **Demonstrated:** the evidence directly establishes the finding.
- **Context-dependent:** the assessment depends on information, intent or
  coordination; explain the dependency and the evidence supporting the assessment.
- **Unresolved:** examined evidence cannot settle the judgment; identify the
  specific missing evidence or competing explanations.

**JDG-2:** Separate a demonstrated observation from its tactical interpretation.
For example, recorded friendly flash exposure does not alone establish that the
flash was a bad decision. Assess its benefits and circumstances too.

**JDG-3:** Use available demo evidence to resolve findings wherever possible.
Positions, timings, both sides' utility, sightlines, view angles and relevant
gameplay frames are expected inputs where recorded. Evidence the system has not
extracted or examined is an analysis gap, not inherent uncertainty in the play.

**JDG-4:** Unresolved can apply to a specific judgment when a recording is missing
or damaged, an unavailable call or assignment is material, or multiple plausible
alternatives cannot be ranked from the evidence. Continue to assess observable
execution and coordination. Do not use missing communications to dismiss an
otherwise assessable round.

## Round context and responsibility

**CTX-1:** Evaluate actions within the evolving round. Explain the player's
available information, options and constraints; how actions preserve or surrender
individual and team advantages; and whether an issue concerns execution,
decision-making or coordination. Account for equipment, time, positions,
teammates, opponents and the objective where relevant.

**CTX-2:** Distinguish analyst knowledge from information available to the player
at that moment. Do not use spectator-only information to prescribe a decision.
Identify consequential moments in favorable, disadvantaged and clutch situations,
including how numerical advantages were used or lost.

**CTX-3:** Judge decision quality separately from the eventual outcome. A win
does not prove every action was correct; a loss does not prove every action was
wrong. Explain how a play affected the situation without claiming that a different
action guarantees a win. Uncertainty about the counterfactual result must not
prevent a supported judgment about the action itself.

## Required finding content

**FND-1:** Every finding, across all four areas, contains:

1. **Finding:** what the player or team did well, did poorly or missed.
2. **Evidence:** the relevant round, moment, events and gameplay frames, placed
   alongside the explanation.
3. **Significance:** how the action affected the situation, options or advantage.
4. **Lesson:** what to repeat or change, including a specific alternative when
   appropriate. Explain why effective plays worked so they can be repeated.
5. **Judgment basis:** demonstrated, context-dependent or unresolved, with a reason.

**FND-2:** A proposed alternative must have been feasible given the player's
information, position, equipment and time. Explain dependencies such as teammate
support rather than assuming they existed.

## Utility assessment

**UTL-1:** Evaluate both utility that was thrown and opportunities to use held
utility. Merely holding a grenade before contact or death is not proof of a mistake.
Include situations outside damaging firearm engagements when relevant to the round.

**UTL-2:** Assess purpose, situation, execution, effect and alternatives. Examine
placement, timing, coverage, enemy and friendly exposure, team coordination and
follow-up where relevant. Consider opponents' utility as part of the situation.
Distinguish observed effects from inferred intent.

**UTL-3:** Recognize useful damage, support, space creation, denial and appropriate
restraint. No damage or flash assist does not automatically mean failure, and a
correct lineup does not automatically mean the decision to throw was useful.

**UTL-4:** Connect effects to the relevant throw where evidence permits. If only
sequence totals are established, do not assign them to every release. Show enough
of setup, release, landing, effect and follow-up to support the actual judgment;
setup screenshots alone cannot establish later coverage or tactical success.

## Prioritization and occurrence counts

**PRI-1:** Organize findings by effect on the round, recurrence and value for
improvement. Present consequential findings first while keeping the full analysis
accessible. Give strengths meaningful prominence and distinguish isolated mistakes
from recurring patterns.

**PRI-2:** Explain relationships between findings. For example, a utility decision
may produce a difficult aim engagement; do not treat every consequence as an
independent underlying failure.

**CNT-1:** Track distinct occurrences of each mistake or pattern across the match,
with links to supporting moments. Multiple frames or consequences of one incident
do not create multiple repetitions. An incident can support different findings,
but overlapping categories must not inflate the count of the same problem.

**CNT-2:** Separate demonstrated mistakes from context-dependent concerns and
unresolved candidates. Where opportunities can be measured, include the denominator
and its definition, such as "missed 3 of 5 suitable opportunities." Do not invent
an opportunity count when suitability has not been established.

## Training and closing summary

**TRN-1:** Every training recommendation addresses an observed shortcoming,
explains the skill or decision to practice and provides a way to assess progress.
Distinguish execution drills, decision-making review and team coordination
exercises. Generic advice such as "train utility" is insufficient.

**TRN-2:** Label suggested repetition targets as training goals. Do not describe
them as established benchmarks without supporting evidence.

**SUM-1:** End with a short match summary listing what went wrong, the occurrence
count for each pattern and what to train. Link each entry to its supporting
findings. Keep concerns separate from confirmed mistakes and identify incomplete
coverage affecting the summary. Preserve meaningful strengths in the review.

## Coaching references

**REF-1:** Ground judgments in demonstrated mechanics and the specific round.
Distinguish established mechanics, broadly useful principles and meta-dependent
choices. Reasonable alternatives and different playstyles are not automatically
mistakes.

**REF-2:** Professional matches, other high-level matches and training sources
provide explained examples of principles and tradeoffs. A professional performing
an action once does not make it universally correct. Check that examples fit the
situation and relevant game version.

**REF-3:** Meta-dependent advice requires a dated source and an explanation of
applicability. A lineup presented as a verified solution requires evidence that
it works on the relevant map version. Explain the conditions favoring competing
approaches when sources conflict. Historical examples alone do not verify the
current meta.

## Evidence presentation and corrections

**UX-1:** Put essential gameplay examples beside findings, without requiring
several dropdowns. Show sufficient lead-in and aftermath to understand the action
and consequence. Use clear annotations where useful; supporting technical records
may expand separately.

**UX-2:** Clearly distinguish actual gameplay, reference footage and illustrative
diagrams. Never present a schematic or reference image as evidence of the player's
actual execution. Missing required visuals are a coverage gap, not a substitute
for showing an unrelated image.

**COR-1:** Let players flag findings and supply missing context. Reassess that
context against recorded evidence; feedback does not automatically overturn a
supported finding. Corrections must update related findings, occurrence counts,
training recommendations and the closing summary consistently.

## Baseline completion

**DONE-1:** A complete baseline review accounts for all four areas, presents
supported strengths and shortcomings with accessible gameplay evidence, identifies
recurring patterns, and delivers the short summary with counts and targeted
training. Clearly identify incomplete analysis.

**DONE-2:** Review completion and finding certainty are distinct. A properly
examined unresolved judgment can belong in a complete review. An unexamined area
is incomplete. Missing required coverage must not be reported as completed analysis.

**DONE-3:** Assess existing features against these requirements. Styling changes,
available buttons or passing code tests alone do not establish the product baseline.
Use saved real-match examples to demonstrate behavior and disclose remaining gaps.

## Scope boundaries

The current implementation is local and single-user. APP-1 through AUTH-1 define
the delivery target, not implemented capabilities. Immediate priorities are
codebase organization, convenient desktop use, faster processing and independent
use by the owner and two friends with shared website/desktop authentication.
The coaching requirements remain the product target throughout this work.

Serving individuals and teams defines coaching coverage, not team workspaces.
The initial website is an account and download hub. Online match storage, synced
reviews, browser coaching, expanded profiles, mobile apps, broader public launch
and monetization are deferred. No calendar commitments, fixed visual design,
hosting provider or technical architecture are established.
