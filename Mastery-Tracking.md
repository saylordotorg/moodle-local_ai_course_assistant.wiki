# Mastery Tracking

Mastery tracking is the per-course substrate the [Adaptive Learning Engine](Adaptive-Learning-Engine) is built on. This page is the deep-dive: schema, scoring math, attempt sources, and configuration. For the higher-level "what does this do for learners and admins" view, start with the engine page.

## Status

Shipped in v3.9.17 (schema + tracking) and v3.9.18 (learner Progress tab). Subtle by default — three independent toggles control whether learners see anything.

## Schema

Two tables.

### `local_ai_course_assistant_objs`

Per-course learning objectives.

| Column | Type | Notes |
|---|---|---|
| `id` | bigint, PK | |
| `courseid` | int, FK to course | |
| `sortorder` | int | Display order in admin and Progress tab |
| `code` | varchar(40), nullable | Short code (e.g. `LO1`); rendered in `[brackets]` next to the title |
| `title` | varchar(255) | Required |
| `description` | text, nullable | Free-text supporting detail |
| `source` | enum | How the row was seeded: `manual`, `competency`, `summary`, `section`, `llm` |
| `external_ref` | varchar(64), nullable | E.g. a `core_competency` id for `source = competency` |
| `prereq_ids` | varchar(255), nullable | Comma-separated upstream objective ids; v3.9.25 prerequisite-gap detection |
| `timecreated`, `timemodified` | int | |

### `local_ai_course_assistant_obj_att`

Attempt records — one row per scored signal.

| Column | Type | Notes |
|---|---|---|
| `id` | bigint, PK | |
| `userid` | int | |
| `courseid` | int | |
| `objectiveid` | int, FK to `_objs` | |
| `iscorrect` | tinyint | 0 or 1 |
| `score` | float | Granular score 0.0–1.0 (used by some sources, not all) |
| `weight` | float | 1.0 for quiz / practice, 0.30 for chat-derived |
| `source` | varchar | `quiz`, `practice`, `chat`, `manual`, … |
| `msgid` | int, nullable | Backlink to the chat message that produced the attempt (for `chat` source) |
| `confidence` | float, nullable | Classifier confidence for `chat` source; null for direct sources |
| `timecreated` | int | |

## Where attempts come from

Three streams.

### Quiz answers (weight 1.0)

`generate_quiz` tags every question with the best-fit objective id from the course's objective list. When the learner submits an answer, `record_objective_attempt` writes one attempt row with `iscorrect = 0|1`, `weight = 1.0`, `source = 'quiz'`. Hallucinated objective ids (LLM occasionally tags a question with an objective that doesn't exist on the course) are dropped at the external boundary so attempt rows never reference stale objectives.

### Practice scoring (weight 1.0)

Conversation-practice and pronunciation-practice rubrics include a per-criterion score against an objective. The practice-scoring pipeline writes attempts the same way quizzes do: `weight = 1.0`, `source = 'practice'`.

### Chat exchanges (weight 0.30)

`conversation_classifier` runs an LLM-as-judge after each user+assistant turn. The classifier prompt lists the course's objectives by id and asks the model to pick the best-fit objective and a mastery signal (correct / partial / wrong / unclear) plus a confidence. Anything below confidence `0.70` is dropped. Surviving signals write attempts with `weight = 0.30`, `source = 'chat'`, `msgid = <assistant message id>`, `confidence = <0.70..1.00>`. The lower weight prevents noisy chat from dominating clean quiz signal.

## Scoring math

Computed lazily by `objective_manager::compute_mastery($userid, $objectiveid)`. No materialized score — every read recomputes. Cheap because it operates on the most recent N attempts only (default N = 8).

```
attempts = the N most recent attempts for (userid, objectiveid), newest first
i        = 0..N-1, index from most recent
decay    = 0.90 (constant)

w_i      = attempt[i].weight * decay^i
numerator   = PRIOR_ALPHA           + Σ (w_i * iscorrect_i)
denominator = PRIOR_ALPHA + PRIOR_BETA + Σ w_i

score    = numerator / denominator   (∈ [0, 1])

status =
   not_started     when count == 0
   mastered        when count >= MIN_ATTEMPTS_FOR_MASTERY AND score >= MASTERY_THRESHOLD
   learning        otherwise
```

Constants today (in `objective_manager.php`):

| Constant | Default | Meaning |
|---|---|---|
| `DEFAULT_DECAY` | `0.90` | Each older attempt counts 90% of the next-newer one. After 8 attempts, the oldest weighs ≈ 43% of the newest. |
| `PRIOR_ALPHA` | `2.0` | Bayesian prior — equivalent to 2 imaginary "correct" attempts before any data. Smooths early signal so a single wrong answer doesn't drop a brand-new learner to 0%. |
| `PRIOR_BETA` | `2.0` | Equivalent to 2 imaginary "wrong" attempts. With ALPHA = BETA, prior is 50%. |
| `DEFAULT_WINDOW` | `8` | How many recent attempts feed the score. |
| `DEFAULT_THRESHOLD` | `0.75` | Score above this flips to `mastered` — once `MIN_ATTEMPTS_FOR_MASTERY` is satisfied. Lowered from 0.85 in v5.3.37. |
| `MIN_ATTEMPTS_FOR_MASTERY` | `3` | Floor: never mark mastered on a single lucky correct answer. |

`mastery_threshold` and `mastery_window` are admin-overridable via plugin settings (v3.9.17). The other constants are class consts; tuning them is a code change.

### Why the threshold is 0.75 (v5.3.37)

The pre-v5.3.37 default was 0.85. With `PRIOR_ALPHA=2 / PRIOR_BETA=2 / DEFAULT_DECAY=0.9 / DEFAULT_WINDOW=8`, the Beta-binomial estimator caps the achievable score at approximately **0.79** even for 8 consecutive perfect attempts at full weight. That made `mastered` mathematically unreachable with default settings — every learner sat at `learning` forever.

The achievable score curve for N consecutive perfect attempts:

| N attempts | Decay-weighted sum W | Score = (2 + W) / (4 + W) |
|---|---|---|
| 1 | 1.000 | 0.60 |
| 2 | 1.900 | 0.66 |
| 3 | 2.710 | 0.70 |
| 4 | 3.439 | 0.73 |
| **5** | **4.095** | **0.75** ← new threshold |
| 6 | 4.686 | 0.77 |
| 7 | 5.217 | 0.78 |
| 8 (window cap) | 5.695 | 0.79 ← maximum achievable |

With `THRESHOLD=0.75`, mastery is reachable in **5 consecutive perfect attempts**. Any wrong answer within the 8-attempt window drops the score below 0.75 — the wrong attempt has to age out of the window before a learner can be promoted to `mastered`. That is intentional: `mastered` is "perfect recent practice," not "mostly correct in the long run."

The v5.3.37 upgrade savepoint (`db/upgrade.php`) updates the stored `mastery_threshold` config from 0.85 → 0.75 only when the existing value is the legacy default; admin customisations to anything other than 0.85 are left alone.

### Mastery decay (v3.9.35 / M4)

When the admin setting `mastery_decay_enabled` is on, the score above is further multiplied by a half-life decay against the most recent attempt's timestamp:

```
age_days        = (now - last_attempt_timestamp) / 86400
decay_multiplier = 0.5 ^ (age_days / half_life_days)
adjusted_score  = score * decay_multiplier
```

`half_life_days` defaults to 30 (admin setting `mastery_decay_half_life_days`). At 30 days since last touch, score is halved. At 60 days, quartered. The status check uses `adjusted_score`, not the raw score, so a previously-mastered objective drops back to `learning` once enough time has passed without a refresh.

Two guarantees:

- **Never demotes to `not_started`.** A learner with any attempts on an objective stays at least at `learning` regardless of decay. The `not_started` status only ever applies to objectives the learner has literally never touched.
- **Default off in v3.9.35 / v4.0.** Decay changes the visible meaning of "mastered" — opt-in until tuning data is in. Planned default-on in v4.1.

The `compute_mastery()` return now includes both `score` (post-decay, used by the status check) and `raw_score` (pre-decay) plus a `decay_multiplier`, so admin diagnostics can see what's happening.

## Toggles

Three independent per-course switches govern what the engine and learners see. All default off.

| Setting | Default | Effect |
|---|---|---|
| `mastery_enabled_course_<id>` | off | Master switch. Enables attempt recording, prompt injection, instructor dashboard mastery view, adaptive quiz fallback, focus-next starter conditional. |
| `mastery_chip_course_<id>` | off | Renders the small mastery progress chip in chat next to the assistant avatar. |
| `mastery_dashboard_course_<id>` | off | Adds a Progress tab in the in-widget settings panel showing per-objective state. |

The two outbound v4.0 surfaces inherit from the master switch — there is no separate "adaptive quiz" or "focus-next starter" course toggle. They appear when objectives exist and the master is on.

The learner-facing weekly digest (v3.9.34) has a *learner* preference, not a course-author setting:

| Preference | Values | How it's set |
|---|---|---|
| `local_ai_course_assistant_digest_optin_<courseid>` | `'1'`, `'0'`, or unset | Soft prompt above chat starters on first visit; or per-user data page |

## Surfaces

What learners and instructors actually see when mastery is on.

### Learner-facing

- **Progress tab** in the in-widget settings panel — per-objective status list, optional, gated by `mastery_dashboard_course_<id>`.
- **Mastery chip** next to the assistant avatar — compact pill summarizing overall progress, optional, gated by `mastery_chip_course_<id>`.
- **Adaptive quiz mode** in Quiz Me setup — only visible when objectives exist on the course.
- **Focus-next starter** in the welcome overlay — only visible when objectives exist on the course.
- **Soft digest opt-in prompt** above chat starters — first visit only, then either acted on or dismissed.

### Instructor-facing

- **Instructor & Instructional Designer Dashboard** at `/local/ai_course_assistant/instructor_dashboard.php?courseid=<id>` shows aggregate cohort mastery per objective. Aggregate-only by default; "Show real names" reveals identities and writes a FERPA audit row each time it's enabled.
- **Weekly instructor digest email** (per-course toggle `digest_email_enabled_course_<id>`, opt-in) carries the cohort-level mastery aggregate.

### Admin-facing

- **Objectives Admin** at `/local/ai_course_assistant/objectives_admin.php?courseid=<id>` — define, edit, reorder, set prerequisites. Multi-select prereqs picker added in v3.9.25.
- **Auto-extraction** of objectives from existing course content via four strategies (manual, Moodle competencies, course summary, section content, LLM extraction) — `objective_manager::detect_best_source` picks the strongest available source.

## Outcomes report (WSCUC, v6.8.28)

Mastery tracking is the substrate; the outcomes report is the accreditation-facing readout built on top of it. It answers the question a WSCUC reviewer asks: for each course outcome, what percentage of assessed students met the benchmark?

- **Page:** `/local/ai_course_assistant/outcomes_report.php?courseid=<id>`, course-nav link, gated on `local/ai_course_assistant:viewanalytics`. Backend: `classes/outcomes_report.php`.
- **Benchmark, not the coaching threshold.** Each outcome is scored against a faculty-set benchmark — admin default `outcomes_benchmark_default` (70%), with an optional per-outcome override (`outcomes_benchmark_obj_<id>`). This is deliberately distinct from `mastery_threshold` (0.75): the benchmark is the *reporting* standard, the mastery threshold is the *coaching* trigger.
- **What it computes.** Per outcome: students assessed (≥1 attempt on that objective), students whose mastery score met the benchmark, and the percent met. Both read from the same `obj_att` mastery signal above, aggregated across the cohort on read (no materialized cohort table).
- **Generic across evidence sources.** Any signal that writes `obj_att` feeds the report — quiz answers, practice, chat-derived (down-weighted), and, since v6.8.30, rubric-scored Soapbox presentations (a rubric criterion mapped to an outcome records a partial-credit attempt). A spoken presentation counts toward outcome achievement exactly like a quiz item.
- **Accreditation export.** `?export=csv` streams a per-outcome CSV (outcome code, outcome, benchmark %, students assessed, met benchmark, percent met) for accreditation reporting.
- **Scope today.** The report is course-scoped. Aggregating course outcomes up to program (degree-level) outcomes is not yet built.

## Operational notes

- `compute_mastery` is read-side only; writing happens in `record_attempt`. No write-time mastery calculation; no batch jobs.
- The cache key for the system prompt (added in v3.9.30) folds in a fingerprint of all per-course toggles, so flipping mastery on or off invalidates cached prompts immediately. No manual `purge_caches.php` needed.
- Attempt rows are not deleted by the conversation-retention sweeper; they're learner-progress data, not chat content. Audit log retention and conversation retention apply only to those tables.
- Hallucinated objective ids from the LLM are dropped at boundary (`generate_quiz`, `conversation_classifier`) — never written to `_obj_att`.
