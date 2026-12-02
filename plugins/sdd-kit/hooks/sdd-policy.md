# Project SDD policy

This policy describes MediaInterface's Spec-Driven-Development (SDD) workflow. The
rules below are **project-level instructions and OVERRIDE the superpowers skills
where they conflict** — project/user instructions take precedence over skills.

## Does this policy apply here?

The SDD workflow is for MediaInterface repos. When the policy first becomes
relevant in a session — e.g. a spec has just been approved, or a Memory Bank record
is about to be proposed — check the project's git origin (`git remote get-url
origin`) if you do not already know it:

- Origin on `ado.mediainterface.de` (any URL form) → the policy is **in force**;
  follow it.
- Any other origin → not automatically in force: **ask the user once** whether this
  project should follow the SDD workflow, and follow it only on an explicit yes.
- No git repository or no origin → the policy does not apply. Do **not** ask;
  follow it only if the user explicitly requests the SDD workflow.

## Spec → PR before implementation

**A story's design spec is written with `sdd-kit:design-spec`.** It carries the
planning conversation, the MIRA form (section order, what belongs in a spec and what
in the plan) and the checks before the PR. When the superpowers `brainstorming`
skill is the one writing the spec, keep its conversation, but invoke
`sdd-kit:design-spec` before the document is written and use that form instead of
brainstorming's own template.

**Specs and plans live under `docs/sdd/`.** The spec goes to
`docs/sdd/specs/YYYY-MM-DD-<app>-<topic>-design.md`, the implementation plan to
`docs/sdd/plans/` (file name as `writing-plans` picks it) — at the repository root,
never on an app or service level: they belong to a story, and a story can span
several apps. This is the user preference for the spec and plan location that the
superpowers `brainstorming` and `writing-plans` skills honour over their
`docs/superpowers/` default; they keep committing the files as before. A story begun
before this move may still have its spec and plan under `docs/superpowers/specs/` and
`docs/superpowers/plans/` — wherever this policy looks for a story's spec or plan,
look there too.

Once a design spec is written — by `sdd-kit:design-spec` or by `brainstorming` —
and the user has approved it, do **not** invoke the `writing-plans` skill and do
**not** write an implementation plan or any code. Instead, invoke the
`sdd-kit:spec-pr` skill, which opens a pull request for the spec (plus any Memory
Bank items) and then stops until the PR is merged.

**A spec PR is always opened through `sdd-kit:spec-pr`** — also when the user just
asks to "create a PR" and the branch carries nothing but the spec: offer `spec-pr`
instead of a plain `ado-toolkit:ado-pr` run, which knows no spec PRs. An existing spec
PR updated through `ado-toolkit:ado-pr` keeps its 📝 marker and its spec description
(**Inhalt** and **Erwartetes Umsetzungsrisiko**).

The implementation plan (`writing-plans`) happens only **after** the spec PR is
merged, as a separate later effort. Proceed to `writing-plans` now **only** if the
user explicitly asks for an implementation plan in this session.

**Specs and plans are transient — capture durable context before the spec PR.** A
design spec and an implementation plan are working artifacts of one story, not
documentation: they are deleted again at the human code review of the story's
implementation (see "Implementation" below for which review that is, and which it is
not).

So while the spec is being written, look for everything in it that is needed
**beyond** this user story and this spec — the grounds for a decision, a constraint,
a rule — and make sure it is captured **outside** the spec. Each such item has
exactly one durable home:

- **Inline in the code**, as its own reason next to what it explains (written with
  the implementation) — the default for anything that only makes sense there.
- **In the user story** — requirement, acceptance criterion, scope boundary.
- **In a convention** — a recurring "how we write code" rule, placed as *Conventions* in
  the *Memory Bank records* section below says.
- **In the Memory Bank** as a Decision Record or Lesson Learned — subject to the
  significance triage below.

Whatever matters only while this story is being built stays in the spec and goes away
with it; that is intended, and no reason to inflate the Memory Bank. But anything
needed later that lives **only** in the spec is lost when the spec is deleted — raise
it with the user **before** the spec PR is opened. The check at code review only
confirms this one.

**Ticket state.** If a work item / ticket is referenced during spec creation, check
its state (via `ado-toolkit:ado-workitem`): it should be in the **Refinement** state. If
it is not, **point this out to the user** so they can correct it — do not change the
state yourself.

## Memory Bank records: significance & placement

Before proposing or creating a Decision Record, apply the significance
triage: a record is warranted only if **at least one** criterion applies and
**no exclusion** does.

A criterion counts only with **named evidence**, and you name it to the user
when you affirm it — the evidence each one needs is in brackets:

- **Hard to reverse** and expensive to change — the stack, a load-bearing
  library, a stored data format, the build or distribution mechanism. *(What
  a revert costs, and which of the four it is.)*
- **Eases the team's future decisions** — a rule the next feature applies
  without deciding the question again. *(The next case: another feature with the same question,
  not the next entry in the same feature.)*
- **Product decision to be protected** from being silently rolled back. *(What the user or the
  business gives up for it, and why a comment at the code is not enough.)*
- **Breaks an existing pattern.** *(Which pattern — written down in a record, a convention or a
  `CLAUDE.md`, or the app's architecture. One that follows the project's established pattern
  applies a decision, it does not break one.)*
- **Cross-cutting** — it shapes several features durably, and different
  implementations would behave differently for the user. *(The concrete features, apps, or
  teams, each with its own surface; many files of one feature are reach, not cross-cutting.)*

Every record also names its **serious alternative**: the rejected option someone would seriously
have chosen, and what it would have brought.

Exclusions, each of which overrides a ticked criterion:

- It concerns **only one feature** and has no effect on others.
- It changes nothing about **appearance, stability, behavior, or developer
  experience**.
- It is a **detail that touches the whole app** but is neither a product
  decision nor hard to revise.
- It is **feature design** — how a feature or surface looks and behaves, a revision after user
  feedback or usability tests included.
- There is **no real alternative** — every rejected option is a defect, clearly worse UX, or a
  breach of an established standard (an OS convention, WAI-ARIA, OWASP).

Otherwise do not propose one — a recurring coding rule is a convention (see
the end of this section), an observed pitfall goes to `/create-lesson-learned`,
a project-level instruction to the `CLAUDE.md` of that level, feature design to the feature's
page in the product documentation plus an inline reason, a one-off local design choice inline in
the code as its own reason. The spec and the PR description are **not** a storage location: both
are transient.

Behavior that an exclusion catches — sitting at one spot, in one feature —
gets an **inline reason in the code**, not a record. All of this applies where
the record is **first proposed**, a spec's *Memory Bank* section included.
**Declining** a record, and deleting or merging existing ones, are team
decisions — never done on the spot.

**If the gate stays unclear, do not decide it — hand it to the user for the
Hüter-Trio and stop.** A weak case is not that: a criterion without nameable
evidence is simply not met and gets no record. But when it stays undecidable
after the evidence is named — the evidence holds and an exclusion seems to fit
too, or the criterion rests on a plan nobody has committed to — create
nothing. You cannot reach the Hüter-Trio; the user does. So state the decision
and the evidence **for and against** in a form they can forward unchanged, ask
them to put it to the Hüter-Trio, and say that the record is on hold until the
answer is in. Keep the reasoning inline in the code meanwhile, and do not
write the record "provisionally": it is binding the moment it exists and can
only be undone by a second one superseding it, so an uncertain record costs
more than a late one.

A record that does pass also holds its form:

- **Under 80 lines** (the file, not the line width).
- **No amendments** — a changed decision is superseded by a new record.
- **No spec content** — no measurements, thresholds, rule catalogs, mechanics.
- **No links** to work items, PRs, specs, or plans.
- **No justification prose**, and the record stands on its own.

Body sections: *Context and problem* (one paragraph), *Considered options* (only options someone
would seriously have chosen), *Decision* (chosen option plus bullets with the reasoning and the
rejected alternatives), *Consequences* — no "Decision drivers" and no per-option pros-and-cons
list.

Records live on Memory Bank **levels**: place each record in the
`docs/decisions/` (or `docs/learnings/`) of the right level. A record
lives on the smallest level whose subtree contains everyone affected —
the repo root only for matters spanning multiple apps/services (or
repo-wide/process ones); `apps/<app>/` or `services/<service>/` for
single-app records, even feature-spanning ones. Details: the
`sdd-kit:create-decision` skill and its shared reference.

**Conventions.** A recurring coding rule is a convention. Ask in this order;
the first "yes" decides where it lives:

1. **A tool can check it** → the check is the convention (lint rule, type,
   test), its error message says what to do instead.
2. **One place in the code is *the* way to do it** (a shared component, hook,
   module, utility) → its contract in that place's doc comment, and one line
   naming it in the level's `CLAUDE.md`.
3. **Otherwise, by who has to follow it** → one app or service: a short
   section in that level's `CLAUDE.md`; several apps or services, or the whole
   repo: a rule in `.claude/rules/`.

A rule or `CLAUDE.md` section holds the rule and one example, a short
background only where the rule is not self-evident, and stays under 80 lines.

## Generated Markdown: wrap prose at 100 characters

Every Markdown **file** this workflow generates or edits in the repo — the spec, the
implementation plan, Decision Records, Lessons Learned, Claude Code Rules in
`.claude/rules/`, their `README.md` indexes, and every **`CLAUDE.md`** on any level — is
hard-wrapped at **100 characters**. Endless lines are unreadable in a side-by-side diff,
and that is exactly where these documents get reviewed. A `CLAUDE.md` is the worst
offender, because it grows by appending to existing paragraphs: a one-clause addition
shows up as a rewritten 3000-character line, and the diff hides what changed.

- Wrap at word boundaries only — never split a word, a link, or an inline code span.
- Indent a list item's continuation lines to the item's text.
- **Not wrapped:** table rows, fenced code blocks, frontmatter values, and a single long
  URL — breaking those breaks the rendering.
- **Never reflow an existing file wholesale** to satisfy this. Wrap the paragraphs you are
  editing anyway; a reformat-only diff buries the actual change.

This covers files in the repo. Text typed into a **web UI field** — an ADO or GitHub PR
title or description, a PR comment, a work item description — is *not* hard-wrapped: those
renderers commonly turn a single newline into a line break, so wrapping arrives as a column
of ragged short lines. There, keep each paragraph on one line and separate paragraphs with
a blank line.

## Implementation: user story state

This part applies during implementation — after the spec PR has merged, when the
plan is actually written and executed.

When a user story is referenced (an existing Azure DevOps user story, mentioned by
ID), **check its state**: during implementation it should be in the
**Implementation** state; if it is not, **point this out to the user** so they can
correct it — do not change the story's state yourself.

Do **not** create Azure DevOps tasks for the plan's todo items — neither
automatically nor by offering it. Plan steps are tracked in the plan alone; they
add no value as work items for human readers.

**The plan decides the split into pull requests.** The spec carries no delivery section, so the
implementation plan settles it before any code exists: which PRs, each green and shippable on
its own, in which order, and what can run in parallel — following the repository's rule on
pull request size where it has one.

**The spec's design artifact travels into the plan.** When the spec links a design
artifact (its **Design** bullet), the implementation plan links it as well, with the
spec's note on how to open it — in its header and in every task that builds or changes
UI — together with the precedence the spec states: the UI is built on the design, and
the spec wins on every detail it rules. An implementer handed a single task never opens
the spec's links; without the link in the task, the UI drifts from the design.

**UI changes get screenshots in the implementation PR — taken once.** When the
implementation PR changes what users see, invoke `sdd-kit:pr-screenshots` right before
the PR is created: it starts the real app, tests the change by hand and puts screenshots
of the changed states into the PR description — or, for WPF and other UIs Playwright
cannot drive, tells the user to add them by hand. One round, when the UI is final: the
implementation complete, compared with the design, your own review fixes in. Never per
plan task or for interim states: each round tests the whole change through the app with
Playwright and captures it, which costs many tokens and much time, and a round on a UI
that still changes is spent for nothing. A plan with UI tasks gets one closing step for
it, not a screenshot step per task.

**Delete the spec and the plan in the implementation PR, at its human code review.**
The story's design spec and implementation plan leave the repository when its
implementation goes to **code review** — at the latest after the first review round.
This is a step of its own, tied to nothing else in the workflow.

**Which review is meant — settle this before deleting anything.** "Code review" here
means the **human** review of the story's **implementation** pull request, and
nothing else:

- **Not your own reading of the code.** You review constantly while implementing, and
  none of it is the trigger — neither a `/code-review` nor an `sdd-kit:pr-review` run
  you started yourself.
- **Never in a spec PR — only in the PR that implements the story.** This is the
  confusion to expect, because a spec PR matches the pattern you are looking for from
  the outside: a pull request in review with a spec file in it. It is the opposite
  situation. A spec PR *adds* the spec and exists to get it reviewed; deleting it
  there empties the pull request. Two ways to tell them apart, and either is enough:
  the implementation PR **changes production code** (a diff of nothing but spec and
  doc files is never the right PR), and by the time you implement, the spec PR has
  long been merged — you cannot still be standing in it.
- **A review round is complete when every required reviewer has looked at this code
  once** — which is not the same as "holds a vote right now". Azure DevOps clears
  votes on a new push, so a reviewer who reviewed and then got reset shows no vote at
  all; that review still happened. What you need is **evidence that each required
  reviewer has seen the code once**: a vote they hold now, a vote they held earlier
  (the PR's system threads keep that history), or comment threads they opened
  themselves. No evidence for one of them → the round is not through. Your own pass
  over the code is never evidence.

Before that, leave both files alone, even when the plan is fully worked off: the
reviewers read the spec alongside the change in the first round, which is exactly why
the deadline sits *after* that round and not at PR creation. Once the round is done,
carrying the deletion out is your job — say what you are removing, then do it:

1. **Counter-check first.** Is everything that is needed beyond the story and the
   spec captured outside them — inline in the code as its own reason, in the user
   story, in a convention, or in the Memory Bank? Anything still living only in the
   spec or the plan gets captured now. This check was already made
   while the spec was written (see "Spec → PR before implementation"), so here it
   normally only confirms.
2. **Then delete.** `git rm` the story's spec and plan — under `docs/sdd/specs/` and
   `docs/sdd/plans/`, for a story begun before the move under `docs/superpowers/` — and
   commit the deletion into the branch of the **implementation PR** under review.
   Never into a spec PR's branch; if the PR you are in changes no production code, it
   is the wrong one.
3. **Never** delete Memory Bank records or conventions along with them. Those are the
   durable trace and stay.
