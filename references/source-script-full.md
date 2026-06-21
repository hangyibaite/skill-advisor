# Source Script — Skilful Skill Creation (Full Lesson)

This is the complete, unedited lesson transcript this skill's discipline is built from. Kept verbatim as the source of truth for tone, sequencing, and the exact rules — use this if any ambiguity comes up about what a rule actually meant in context.

---

# **Skilful Skill Creation**

Today, you're learning the exact blueprint to design AI skills the *right* way, and we'll do that by creating a skill from scratch.

To do this right, you have to master the core mental model, which boils down to three rules:

Rule 1, your skill needs to be concise as hell. Your AI already knows React, Python, and the capital of France. A skill exists *only* to teach it what *you* specifically do. That means you add nothing more than your unique vetting heuristics, and your specific client onboarding sequence.

Rule 2, exploit progressive disclosure. Don't cram a massive system prompt into your AI's face every single prompt.

Rule 3, is the most important: a skill is the codification of a *successful* run, not a wish list. You cannot write a good skill until you and your agent have walked the workflow end-to-end at least once, or twice, or three times. This means you cannot design a skill in a new chat. You will end-up overexplaining things that are not needed and missing out on ideas that are super important. This means you **will** end up making yourself a rubbish skill that does not work.

So, how do we avoid building a total dumpster fire? We need to understand what a skill looks like.

Every skill lives inside its own folder, and it looks exactly like this:

skill-name/

├── SKILL.md        ← Required. The brain of the operation.

├── scripts/        ← Optional.

├── references/     ← Optional.

└── assets/         ← Optional.

### Part 1: The YAML Frontmatter (The Velvet Rope)

At the very top of your file is the YAML frontmatter. This is the *only* thing your agent sees when it's browsing its filing cabinet.

---

name: skill-name-here

description: What it does AND exactly when to trigger it.

---

### Part 2: The Markdown Body (The Instructions)

The rest of the file is the Markdown body, which *only* loads after the AI matches the description.

You should always keep this under 500 lines. Don't give the AI a philosophical lecture on *why* marketing matters because that wastes tokens and has little to no impact.

Give imperative and actionable commands: *"Do this, then do that."*

Like your elementary school essays, Show Don't Tell. Always use concrete input-output examples instead of trying to abstract some concept.

If your workflow has multiple branches — like one for Twitter and one for LinkedIn — don't stuff them all in here. Put those separate branches into the `references/` folder and have `SKILL.md` act as the traffic cop to route the AI **only** to the folder it needs.

And finally, if a step is purely deterministic — like generating a chart, converting a file, or heavy formatting — do not ask the LLM to hallucinate its way through it. Write a Python or Bash script, put it in the `scripts/` folder, and tell the AI: *"Run this script now."* Scripts are cheaper, 100% reliable, and don't eat up your token context.

Alright, now, how do we actually build one of these things without losing our minds? We use the five-step loop of creation. It is a beautiful, recursive process.

### Step 1: Brain Check

First, identify the workflow in your head. You need to be able to describe, in plain English, what you want done and exactly what "doing it properly" looks like. If you can't explain it to a human, you are not ready to make an AI skill — but you **are** ready to go sit in a quiet room and figure out your own workflow first.

### Step 2: The New Hire Trial

Now, open a chat and walk the workflow with your agent manually, step-by-step. Do *not* write instructions yet. Treat the AI like a slightly enthusiastic, incredibly literal new hire on day one. Let it mess up, then scold it and ask it to fix. Keep doing this until you get the output you want.

Then do this whole thing again to make sure it's going to be consistent.

Do it two more times if you want to be absolutely sure but I've found that doing it twice to three times is usually enough.

### Step 3: Create the Skill

Once that perfect, successful run is sitting right there in the chat history, you hit the AI with the inception move. And tell it: *"Look at what you just did. Now, create a `SKILL.md` file so future-you can do it without me."* The agent has all the context because it literally just lived through it and your skill is going to have 95% of what it needs to work flawlessly.

### Step 4: Use The Skill

Load up your shiny new skill and use it. And then... watch it fail. Because it ***will*** **fail.** I guarantee you this. There is no scenario ever where it will succeed on your first try.

Say it with me. **It will fail.**

You **will** be pissed but you will need to go through this with every new skill you create. When it eventually faceplants, **do not throw your laptop out the window.**

This is the highest-leverage moment in the entire process. Because this is where it learns to not cock up again.

Ask the agent: *"What broke and why?"* Find the exact ambiguous step or missing field, force the agent to fix the current run, and command it to update the skill so it never makes that stupid mistake again.

### Step 5: Repeat

Repeat Step 4 until the AI stops breaking things. It usually takes 4-5 times but can go up to 10 if you're unlucky or did one of the previous steps wrong. It **is** more than you'd think but that's just what it takes to get the AI to understand what you need. Each time you repeat, the AI will fix one broken thing. And eventually the skill will stabilise, and then congratulations — you just automated yourself out of a chore.

### What NOT to Do

So, to sum up, there are 5 things you absolutely must NOT do when creating skills:

Rule 1, stop handwriting skills from scratch before doing the work. If you do, you'll specify things that don't matter and completely miss the things that do.

Rule 2, stop downloading other people's skills blindly. They are good but you should nuance and tailor them to your own needs especially on highly personal projects.

Rule 3, stop putting workflow-specific knowledge into your `CLAUDE.md` or `AGENT.md` files. That is a massive context tax you are paying on every single turn. Put them in skills instead.

Rule 4, don't try to spec the skill before the agent has actually failed. You are not an LLM. You don't know what the failure modes are yet so do not invent it yourself.

And Rule 5, do not proliferate skills. Do not build ten mediocre skills before you've made *one* work. Get one agent and one skill to flawless performance. *Then* you can add the next.

---

## Supplementary Note (from build-context doc)

Why this matters for the build, not just nice-to-have:

Per skill-creation Rule 1 — concise, only what the AI doesn't already know. Claude already knows how a given tool works generically. What it doesn't know is the opinionated stack and decision logic — when to recommend one tool vs. another, and why. That's the actual content a skill needs to encode, not generic software tutorials.

This changes the checklist shape. A step that just says "QC the asset" isn't sufficient — it needs to specify the actual standard being checked against and the actual tool used to check it. Vague task labels are not opinion. The opinion is the specific decision logic underneath.
