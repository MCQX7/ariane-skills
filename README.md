<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.png">
  <img alt="Ariane. Your design system, AI-ready. A suite of agents for Claude Code." src="docs/assets/banner-light.png">
</picture>

<p align="center">
  <a href="https://mcqx7.github.io/ariane-skills/"><img alt="The overview" src="https://img.shields.io/badge/overview-online-1f47c7?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-111111?style=flat-square"></a>
  <img alt="For Claude Code" src="https://img.shields.io/badge/for-Claude%20Code-111111?style=flat-square">
  <img alt="Built for Opus" src="https://img.shields.io/badge/built%20for-Opus-111111?style=flat-square">
  <img alt="Figma" src="https://img.shields.io/badge/Figma-official%20connector-111111?style=flat-square">
  <img alt="Written in French, names in English" src="https://img.shields.io/badge/written%20in-French-111111?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.fr.md">Français</a></p>

---

Ariane is a suite of agents for [Claude Code](https://claude.com/claude-code) that
helps a Figma design system make the move to AI readiness. It cleans up your
components so that an agent (a coding assistant, a screen generator) understands them
without guessing: names that say what things do, a structure without empty shells,
reliable descriptions.

Before touching anything, Ariane checks. It tells you whether a component is built well
enough, and if not, what needs reworking, as issues ready to become tickets for the
design system team. You decide at every step. Ariane never writes anything without
saying so, and never deletes the old component.

> [!NOTE]
> **Ariane is written in French.** Expect French in its verdicts, tickets and
> descriptions. **The names it sets are in English**. See [Language](#language).

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/flow-dark.png">
  <img alt="A Figma link comes in. The orchestrator finds the target and chains the steps: check, proposal, layers, properties, descriptions, validation, through the official Figma connector. Components an agent understands come out, with tickets for the design system team. Everything rests on Ariane's reference files." src="docs/assets/flow-light.png">
</picture>

1. **The check** reads a component (or a board, or several links) and gives a
   verdict: "well built" or "needs rework". It lists at most five issues, each ready
   to paste into a ticket, at most three questions for the design system team, and a
   plan to fix it. It writes nothing in Figma.
2. **The proposal**, if you ask for it: a copy corrected according to the plan,
   placed next to the original. The original and its instances don't move. A
   well-built component skips this step.
3. **Naming**, in a fixed order: layers first, then properties and the component's
   name, then descriptions. Each step only starts if the previous one is entirely
   clean, with no open question.
4. **Validation**, once you've reviewed the copy: it takes the proper name and the
   original's place; the old one moves to a "waiting for migration" page, removed
   from publishing, with all its instances intact.
5. **Replacing in screens**, later and only if you ask: instances of the old
   component move to the new one, in batches, after a survey and a dry run.

On a **screen** (a mockup with no main component), Ariane only handles layers:
there are no properties or descriptions to write.

## What a run produces

| Output | What it contains |
|---|---|
| The tickets page | `tickets/<date>-controle-<target>`: the verdict per component, each issue written as a ticket (what's wrong, why it gets in the way, what to do, where), the questions for the design system team and the plan. A readable page, with a button to copy each ticket, which stays after the session. |
| The corrected copy | In Figma, next to the original: the component rebuilt according to the plan, verified by a fixed script before it's handed to you. |
| Names | Layers, properties and the component's name, in English, the same from one run to the next: camelCase, `show`/`is`/`has` for booleans, function rather than appearance. |
| A clean structure | Frames that do nothing are removed, after proving that the rendering doesn't move by a single pixel. |
| Descriptions | What the component is for, what it contains, where it lives, what it shouldn't be confused with. Shown to you before they're written. |
| The review page | `tickets/<date>-revue-<target>`: for each copy, what was done, what's left to do by hand, and the ticket to copy. |

## Language

Ariane is written **in French**: its verdicts, tickets and descriptions are in
French. **The names it sets are in English** (layers, properties, components),
following fixed conventions: camelCase, `show`/`is`/`has` for booleans, function rather
than appearance. Its naming conventions include a French-to-English table of interface
vocabulary: Ariane works best on a design system whose source names are in French or
English.

## Getting started

**You need:**
- **[Claude Code](https://claude.com/claude-code)**, preferably with an Opus model:
  Ariane was tuned on Opus.
- **The official Figma connector** (Figma's MCP server), **with write access
  enabled**. Ariane always goes through it.
- **git**, to get Ariane and its updates.
- **A Full or Dev seat on a paid Figma plan** (Professional, Organization or
  Enterprise), and **a file that belongs to that plan**. Figma limits calls to its
  connector: 20 a month on the free plan (Starter) or with a View or Collab seat, 200
  a day with a Full or Dev seat on Professional or Organization, 600 on Enterprise
  ([Figma's limits](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)).
  Ariane reads a lot: 20 calls a month aren't enough for a single component.
- A Figma components file you can edit.

**Then:**

1. Get Ariane and open Claude Code in its folder:
   ```bash
   git clone https://github.com/MCQX7/ariane-skills.git
   cd ariane-skills
   claude
   ```
   The skills live in `.claude/skills/`: they're active as soon as you open Claude Code
   in this folder. That's the simplest way to work: one folder per design system, which
   keeps its own lexicon and memory.
2. **Put the safety net in place** (below): on a published library, a Figma branch.
3. Copy the link of a component in Figma and write, for example: "Check this
   component: `<link>`". On your first run, Ariane creates your project's three files
   (below), empty.

**Updates**: Ariane fetches the latest version of the repository itself (`git pull`)
at the start of each run.

> [!CAUTION]
> **On a published library, work in a Figma branch.** Renaming a component or a
> property reaches every file that uses the library when you publish, and going back
> to an older version of your file no longer changes that. A branch also gives you a
> readable comparison of everything Ariane did. On a screen, Figma's version history
> is enough.
>
> Ariane can't create branches or versions: it asks you to confirm the safety net is
> in place.

### Telling Ariane about your product

Three files in `.claude/skills/ariane-referentiels/` belong to your project. Ariane
creates them empty on your first run, from their templates (`modeles/`), and works
without you filling them in. They stay yours: git doesn't track them, so Ariane's
updates never touch them.

| File | What it holds | Who writes it |
|---|---|---|
| `cadre-mission.md` | what the Figma file doesn't say: your design system's constraints (how it carries its brands, its themes), your product's rules (a fixed text, a forbidden combination), your answers to the check's usage questions | you; Ariane suggests lines at the end of a run, written only if you approve them |
| `lexique-mission.md` | your domain's vocabulary: the words of your business and their translation, your product names, options specific to your project, and the interface words you approve during a run | Ariane suggests, you approve; you can also write what you already know in advance |
| `journal-descriptions.md` | the memory of approved descriptions, to find neighbouring components from one session to the next | Ariane only, after your GO |

The first one helps most: a few lines on what your product imposes save the check
from asking questions you already know the answer to.

When you move to another design system, delete these three files: Ariane creates them
empty again on the next run.

<details>
<summary><b>Having Ariane in all your projects</b> (instead of one folder per design system)</summary>

Add one link per folder, from the root of the repository:

```bash
mkdir -p ~/.claude/skills
for s in .claude/skills/*/; do
  ln -sfn "$PWD/${s%/}" ~/.claude/skills/"$(basename "$s")"
done
```

The link to `ariane-referentiels/` is essential: each skill looks for its reference
files next to itself. If it can't find them, it stops and says so, before reading or
writing anything in Figma.
</details>

<details>
<summary><b>Write permissions</b> (why Claude Code asks for your approval)</summary>

Ariane writes its description log, and the lexicon or the project frame when you
approve a line, in `.claude/skills/ariane-referentiels/`. Claude Code protects
everything under `.claude/`: it asks for your approval before writing there, and a
session run with nobody at the keyboard (`claude -p`) can't write there at all.
</details>

## A first run, step by step

Open Claude Code in Ariane's folder, copy the link of a component (or a board of
components) in Figma, and just talk. The only entry point is `/ariane-orchestrator`,
but you don't need to name it: a Figma request is enough.

1. **Check**: "Check this component: `<link>`". You get the verdict, the issues, the
   questions for the design system and the plan. If there's a usage question ("is
   this component also used for…?"), Ariane asks you and completes the plan with your
   answer. Then it asks what's next.
2. **Choose what's next**, from three choices, each saying what it does:
   - *build the proposal* (only if the verdict is "needs rework"): a corrected copy
     next to the original, then its full naming;
   - *rename*: layers, properties and descriptions, directly on the component;
   - *stop here*: nothing is written.
3. **Answer the questions**: when a name really can't be decided, Ariane marks it
   `❓` and asks you to settle it before going on. Descriptions are shown to you
   before they're written: nothing is written without your GO.
4. **Review the copy**, in Figma, next to the original, with its review page in
   `tickets/`. Give feedback in plain words ("on the copy, the button should…"); it's
   applied to that copy.
5. **Validate**: "The copy is approved: `<proposal link>`". The copy takes over, the
   old one goes to "waiting for migration", the file's descriptions follow.
6. **Later, migrate the screens**: "Replace the old component with the new one in
   this file's screens". Ariane never suggests this on its own.

## Asking for just one thing

Not every request goes through every step. Ariane works out the target from your link
and stops where you asked, then suggests the next step without running it on its own.

| You ask | You get |
|---|---|
| "Check this component: `<link>`" | The verdict, the issues as tickets, the questions for the design system and the plan. Nothing written in Figma. |
| "Check these boards", with several links | One verdict per component, with its issues as tickets. |
| "Build the proposal" | A corrected copy next to the original, then its full naming, and its review page. |
| "Rename this component" | Layers, properties and descriptions, directly on the component. |
| "Clean up this screen" | The screen's layers: names and structure. |
| "The copy is approved: `<link>`" | The copy takes the original's place; the old one is set aside, with its instances intact. |
| "Replace the old component in this file's screens" | The instances move over, in batches, after a survey and a dry run. |

## The skills

| Skill | What it does |
|---|---|
| `ariane-orchestrator` | The entry point: finds the target, chains the steps, routes the check, proposal, validation and replacement. |
| `ariane-check-component` | The check, read only. |
| `ariane-rebuild-component` | The proposal: a copy corrected according to the plan, verified by a fixed script. |
| `ariane-rename-layers` | Layers and structure (removal of useless frames, proven to the pixel). |
| `ariane-rename-props` | Properties and the component's name. |
| `ariane-describe-components` | Component descriptions. |
| `ariane-replace-instances` | Replacing in screens, on request only. |
| `ariane-referentiels/` | Conventions, patterns, component types, and the three files of your project. |

## How it's organised

Three layers that never mix:
1. **The method**: the `ariane-*` skills and the reference files about the craft
   (naming conventions, interface patterns, component types drawn from public design
   systems). It contains nothing project-specific and is the same for everyone.
2. **Your project**: the three files in `ariane-referentiels/` (frame, lexicon,
   description log). Git doesn't track them; changing design systems means deleting
   them.
3. **Your traces**: the tickets and review pages, in `tickets/`, in the folder where
   you run Claude Code. Git doesn't track them either.

## Time and cost

Ariane reads a lot before writing, on purpose: a stable name and an accurate
description require knowing the whole component. Expect one long session per
component handled end to end (check, copy, naming): around half an hour, and from a
few dollars to about fifteen on Opus depending on the component's size. A check on
its own is much shorter. Run a single component first to measure it on your side.

## What Ariane doesn't do

- **It never deletes the old component**: it's renamed, set aside and removed from
  publishing; its instances stay in place until migration.
- **It doesn't judge completeness**: a missing state isn't a defect for the check. It
  judges what is built.
- **It doesn't create branches, versions or publish** in Figma: you publish.
- **It doesn't touch other files**: only the one you give the link to.
- **It doesn't replace anything in screens** unless you explicitly ask.
- **It doesn't fill the lexicon on its own**: every new word waits for your approval.

## Golden rule

Nothing from your project goes into the method: no names, no words, no examples taken
from your design system. Everything specific to your project lives in its three files,
and the words you approve go into your lexicon, never into the files that ship with
Ariane.

## Versions

What changes from one version to the next: [CHANGELOG.md](CHANGELOG.md).

## Licence

[MIT](LICENSE). You're free to use, modify and redistribute it, as long as you keep the
copyright and licence notice.
