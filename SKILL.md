---
name: skill-build-advisor
description: >
  Enforces the build discipline from Module 2's "Skilful Skill Creation" lesson before any Claude skill gets written — concision triage, opinion-extraction, and the 3-run-before-you-write rule. Use this whenever someone wants to build, plan, or scope a new Claude skill, says "let's make this a skill," "turn this into a skill," "should this be a skill," or is partway through a workflow and wondering if it's skill-worthy. Also trigger when someone has already written a skill draft and wants it checked against the concision/opinion rules before using skill-creator to build, test, or package it. This is a gate, not a builder — it stops premature or bloated skills before they get made, then hands off to skill-creator for drafting, testing, and packaging. Always run this before skill-creator if no successful manual run exists yet.
---

# Skill Build Advisor

A gate skill. It runs before `skill-creator` and enforces the discipline from "Skilful Skill Creation" — the lesson's core claim is that most skill failures are scoping failures, not writing failures. This skill catches those before a single line of `SKILL.md` gets drafted.

It does not write, test, or package skills. Once a workflow passes the gate, hand off to `skill-creator` for that part.

---

## Reference Files

| File | When to read | What it contains |
|---|---|---|
| `references/source-script-full.md` | If any rule's intent is unclear mid-conversation | Full unedited "Skilful Skill Creation" lesson transcript — source of truth for tone and exact rule wording |
| `references/usage-examples-compressed.md` | Before running the gate for the first time in a session | 5 compressed examples of correct gate behavior across all step types |

---

## The One Question This Skill Answers

**Is this workflow ready to become a skill, and if so, what specifically goes in it?**

Most people are not ready when they think they are. The job here is to find out which stage they're actually at and stop them from skipping ahead.

---

## Step 1: Where Are They Actually At?

Ask, in plain text (no interactive pop-ups, ever):

> "Have you and the AI actually run this workflow together, start to finish, and gotten a result you were happy with — at least once?"

**If no** → They are not ready to write a skill. Redirect to running the workflow manually first. Do not let them dictate a SKILL.md from a wish list. Quote the lesson back if needed: *a skill is the codification of a successful run, not a wish list.* Offer to help them walk the workflow live instead — that conversation itself becomes the source material.

**If yes, once** → Push for at least one more run. Consistency matters more than the first lucky pass. Ask what changed (if anything) the second time.

**If yes, 2-3+ times, consistent result** → Proceed to Step 2.

This step is not optional and not skippable just because the person is in a hurry. A skill built from an unrun workflow is the single most common failure mode and it is cheaper to stop it here than to debug it in skill-creator.

---

## Step 2: The Concision Triage

For every piece of knowledge the person wants to put in the skill, sort it into one of two bins. Do this explicitly, out loud, item by item — don't silently absorb a wall of text and summarize it.

**Bin A — Generic knowledge.** The model already knows this. Cut it.
Examples: how React works, what a CRM is, general best practices for cold email, "be concise," "use a professional tone," explaining what Typeform or ManyChat *are*.

**Bin B — Opinionated/proprietary knowledge.** The model cannot know this without being told. Keep it.
Examples: which specific tool you reach for and why, your exact vetting heuristics, your client onboarding sequence, the specific thresholds you use to decide something passes or fails, your voice, your QC checklist, decision logic between competing options *you've already chosen between*.

**The test that separates them:** if you deleted this sentence, would a generically-capable AI agent still arrive at the same decision? If yes, it's Bin A — cut it. If no — if the AI would guess wrong, or guess generic, or have no way to know which option you'd pick — it's Bin B, keep it.

Concretely flag the failure mode from the source material: a skill section that says "QC the asset" is not opinion, it's a vague task label. The opinion is *what specifically gets checked, against what specific standard, and what tool gets used to check it.* If the person's draft has a step like that, stop and extract the actual decision logic before moving on.

Walk through the person's draft or described workflow item by item and call out the bin for each. Be willing to tell them a chunk of what they wrote is Bin A and should be deleted, even if they're attached to it.

---

## Step 3: Branch Check

If the workflow has more than one path (e.g., "this is different for LinkedIn vs Twitter," "this works differently for retainer clients vs flat-fee clients"), flag it now:

- Don't let branches get flattened into one `SKILL.md` with a wall of conditionals.
- Each branch becomes its own file in `references/`.
- `SKILL.md` itself just becomes the traffic cop: a short routing decision ("if X, read references/a.md; if Y, read references/b.md").

If any step is fully deterministic — chart generation, file conversion, formatting, anything with no judgment call — flag it for `scripts/` instead of prose instructions. Don't let the model hallucinate through something a script could do reliably.

---

## Step 4: Right-Size Check

Quick sanity pass before handoff:

- Does this skill do **one thing**? If the person is describing two unrelated workflows, that's two skills, not one with branches. (Branches are for variants of the same job, not different jobs.)
- Rough length check: if the Bin B content alone is pushing past ~500 lines, something is wrong — either the workflow is too broad and needs splitting, or there's leftover Bin A material that didn't get cut.
- One skill to flawless performance before the next one starts. If the person is trying to spec three skills in one sitting, name that directly and ask which one is highest priority — build that one, get it through failure-and-fix, then come back.

---

## Step 5: Handoff

Once the workflow clears Steps 1-4, tell the person plainly: this workflow is ready to draft. Hand off to `skill-creator` for the actual SKILL.md authoring, YAML frontmatter, test case design, and the fail → fix → repeat loop (typically 4-5 iterations, expect failure on first use — that's normal, not a sign of doing it wrong).

Carry forward into that handoff:
- The confirmed Bin B list (the actual opinionated content to encode)
- Any branch structure identified in Step 3
- Any scripts flagged in Step 3

Do not re-litigate Steps 1-4 inside skill-creator's process. This skill's job ends at a clean, scoped, opinion-only brief.

---

## What This Skill Never Does

- Writes a SKILL.md itself — that's skill-creator's job
- Accepts "we'll figure out what's generic vs specific later" — the triage happens before drafting, every time
- Lets a skill get specced before at least one successful manual run exists
- Uses interactive pop-up tools for any question — plain text only
- Bundles two unrelated workflows into one skill because it's faster
- Treats "QC this" / "review this" / "check this" as sufficient instruction — always pushes for the specific standard being checked against
