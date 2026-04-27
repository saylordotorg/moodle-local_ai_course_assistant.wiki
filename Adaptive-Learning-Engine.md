# Adaptive Learning Engine (v4.0)

The Adaptive Learning Engine is the v4.0 product chapter for SOLA. It turns the learner-mastery signal that the system has been collecting since v3.9.17 into outbound action — adaptive quizzes, next-best-action coaching, and a weekly learner-facing email — without requiring any new admin work beyond enabling the existing mastery toggle and defining objectives.

This page is the canonical end-to-end description. Other pages cover the supporting detail:

- [Mastery Tracking](Mastery-Tracking) — schema, scoring, attempts, prereqs.
- [Admin Settings](Admin-Settings) — per-course toggles, scheduled task cadences.
- [Migration to v4.0](Migration-to-v4) — what changes for sites coming from v3.4.x or v3.9.x.

## What the engine reads

Three streams of signal feed the engine. All three already existed in v3.9.x; the engine doesn't add data sources, only new uses for them.

| Source | Where it comes from | Weight |
|---|---|---|
| Quiz answers | `generate_quiz` tags every question with the best-fit objective; `record_objective_attempt` records correct/wrong | 1.0 |
| Practice scoring | Conversation and pronunciation practice rubrics tag scores against objectives | 1.0 |
| Chat exchanges | `conversation_classifier` runs an LLM-as-judge after each turn, tagging the turn with its best-fit objective and a mastery signal (correct / partial / wrong / unclear). Drops anything below 0.70 confidence. | 0.30 |

`objective_manager::compute_mastery($userid, $objectiveid)` rolls those attempts forward with a recency-weighted average and emits one of three statuses per objective: `not_started`, `learning`, `mastered`.

## What the engine produces

Three outbound surfaces, all per-course, all gated on the master `mastery_enabled_course_<id>` toggle.

### Inbound — the system prompt

Every chat request that flows through `sse.php` carries a "Learning Objectives (mastery state)" block injected by `objective_manager::build_prompt_injection`. The block lists every objective in the course with the learner's current status and notes any prerequisite gaps. The assistant sees this on every turn, so its answers naturally tilt toward what the learner needs to practise.

This has been live since v3.9.17. It's the foundation everything else is built on. There is no admin knob for it — it follows the master mastery toggle.

### Outbound surface 1 — adaptive quiz mode (v3.9.33)

In the Quiz Me setup panel, when a course has at least one objective defined, learners see an option labelled **Adaptive — focus on my weak spots**. Picking it tells `generate_quiz` to:

1. Pull the three weakest objectives for this learner via `objective_manager::get_weak_objectives`.
2. Build a system prompt that biases every question toward those three objectives, distributed by weakness.
3. Require at least one beginner-friendly question so the learner can re-anchor on basics.

Falls back to AI-guided silently when mastery is off for the course or no weak data exists. No new admin setting; reuses the existing mastery toggle.

### Outbound surface 2 — "What should I focus on?" starter (v3.9.33)

A new built-in conversation starter `focus-next` appears on courses where mastery is enabled and at least one objective is defined. Click it and the assistant answers in natural prose using the per-objective mastery snapshot already in its system prompt. No new external function, no new data source — the snapshot does the work.

The starter is conditionally rendered (conditional flag `'mastery'`), so courses without objectives don't see it.

### Outbound surface 3 — weekly learner digest email (v3.9.34)

The first SOLA-driven outbound email channel. Opt-in only.

A new soft prompt above the chat starters offers `Want a short weekly email with what to focus on next?` the first time a learner opens SOLA on a mastery-enabled course with at least one objective. Yes/No chips record the choice. The prompt is rendered server-side from the Mustache template — no flicker, no AJAX-after-load.

Once opted in, the scheduled task `\local_ai_course_assistant\task\learner_weekly_digest` (Mondays 09:15 server time) computes the learner's three weakest objectives and sends a personalized text + HTML email with deep links back to the course. Empty-state silent skip — no objectives, no weak data, no email.

The per-user data page (`/local/ai_course_assistant/settings_user.php`) is the permanent management surface for unsubscribe.

## How the toggles compose

Three switches gate the engine:

```
mastery_enabled_course_<id>
   ├── governs the prompt-injection block
   ├── governs the focus-next starter availability
   ├── governs the adaptive quiz fallback behaviour
   └── governs whether the weekly digest task processes the (learner, course) pair

mastery_chip_course_<id>          → optional learner-facing chip in chat
mastery_dashboard_course_<id>     → optional learner Progress tab
```

The two opt-ins for individual surfaces are:

- **Per-learner digest opt-in** (`local_ai_course_assistant_digest_optin_<id>` user preference) — set by the soft prompt or by the user-data page. Default unset.
- **Per-course digest enable** (`digest_email_enabled_course_<id>`) — note: this is the *instructor* digest from v3.9.20. Don't confuse it with the learner digest, which has no course-author toggle (it's pure learner-controlled opt-in).

## What's not in the engine yet

Four follow-on milestones that the v4.0 plan defers, in priority order:

1. **Mastery decay model** — half-life on `last_practiced` timestamp so previously-mastered objectives quietly drop back to `learning` and re-surface for refresh. Behind a feature flag while we tune the half-life with real data.
2. **Mastery-tagged flashcards** — adds an `objectiveid` column on the flashcards table; SM-2 scheduling biases card surfacing by mastery state.
3. **Cohort percentiles** — opt-in "you're top 25% on this objective" framing. Privacy implications real; deferred to v4.1.
4. **Structured next-best-action external** — the v3.9.33 chip uses a templated chat prompt; a structured `get_next_best_action` external would let other surfaces (the digest, study plans, third-party integrations) consume the same recommendation without a fresh LLM call each time.

## Where to look in code

| Concern | File |
|---|---|
| Mastery scoring math | `classes/objective_manager.php::compute_mastery` |
| Prompt injection of mastery state | `classes/objective_manager.php::build_prompt_injection` |
| Adaptive quiz prompt assembly | `classes/external/generate_quiz.php` (search `__adaptive__`) |
| Focus-next starter conditional | `classes/starter_manager.php` (search `'mastery'` conditional) |
| Learner digest task | `classes/task/learner_weekly_digest.php` |
| Digest opt-in storage | user preference `local_ai_course_assistant_digest_optin_<courseid>` |
| Soft opt-in prompt rendering | `classes/hook_callbacks.php::digest_optin_state` + `templates/chat_widget.mustache` |
| Chat-side opt-in click handler | `amd/src/chat.js` (search `aica-digest-optin`) |
| Set opt-in external | `classes/external/set_digest_optin.php` |
| Conversation-side mastery classifier | `classes/conversation_classifier.php` |
