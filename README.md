# AI Assistant Setup

https://chrysisnetworks.com/claude-skills/ai-assistant-setup

> The website page is live. Email delivery through the website is not enabled yet. Install from this repository or download the [release ZIP](https://github.com/tylahfam97/ai-assistant-setup/releases/tag/v1.0.0).

A Hermes Agent skill that interviews you, one question at a time, and writes the rulebook your agent reads before it does any work. Twelve questions. What comes out is a plain-text rulebook for your business and a one-page map of the stages after it.

An agent nobody has briefed fills the gaps itself. It guesses what the business does, takes actions nobody cleared and reports a job as done when it was only drafted. This skill gets those answers out of the owner's head and into a file the agent loads every session.

Written for Hermes Agent first. It also runs in Claude Code and Claude.ai (see the end of this page).

Version 1.0.0, 2026-12-03.

## What you get

### The rulebook, in four parts

| Part | What it settles |
|---|---|
| **1. What the assistant knows** | The business, who it serves and where (which sets the timezone). Who is on the team and who decides money, customers and staff. The first three jobs. Which tools the work lives in, by name only. How the business sounds and what must never be said about it. |
| **2. What it may do** | Three tiers: **On its own**, **Ask first** (every line names the person who is asked) and **Never**. Anything the rulebook doesn't list counts as ask first. No reply is not approval. |
| **3. Proof of Done** | For each first job, the place the owner will look to see it's really done. Then six rules: name that place before saying "done"; report the stage actually reached (prepared, done in the tool, or seen where the owner looks); treat a tool's or another agent's "ok" as a claim until the result itself is opened; read an empty result as "unknown" until the check could have seen the thing; after a timeout, look for what already happened before trying again; skip all of it for a plain question. |
| **4. How it reports** | Every finished task ends with **Result / Checked (how) / Not checked (why) / Needs you**. Length, order and when to interrupt come from the owner's answers. Times are in the owner's timezone. |

The rulebook runs 60 to 110 lines and never over 150. Any line filled from a default is marked `[DEFAULT]`, and any fact nobody gave is marked `[NOT ANSWERED]`. Both get listed under **Open items**, so you can see what still needs a real answer.

### The map

One page naming eight stages after the rulebook, from "Rulebook in place" to "More than one assistant", each marked `done today`, `now`, `next`, `later` or `not needed yet` from your answers. A small table shows which of your first jobs need a tool connection or an approval step. It names stages. It doesn't explain how to do them.

### How the interview runs

- Questions come in a fixed order, one per turn, each with an example answer.
- `skip` or `not sure` works on any question. The skill writes in a default and marks it. The questions about what the agent may do (6, 7, 8 and 12) default to the strict side.
- `write it` ends the interview early.
- It never guesses a fact about the business. No answer and no default means `[NOT ANSWERED]`.
- Don't paste passwords, keys or customer records. If one slips in, the skill leaves it out of the rulebook and tells you so.
- Before handing over, the agent is told to check its draft against ten rules (structure, no leftover placeholders, every ask-first line names a person, no action in two tiers, and so on) and fix what fails.

## Install on Hermes Agent

The skill is one folder named `ai-assistant-setup` with `SKILL.md` at its top level. Keep that folder name.

**Default profile with Node.js and npm:** run the third-party `skills` installer against this public repository:

```bash
DISABLE_TELEMETRY=1 npx --yes skills@1.10.1 add tylahfam97/ai-assistant-setup \
  --skill ai-assistant-setup --agent hermes-agent --global --yes
hermes skills list
```

This installs into `~/.hermes/skills/ai-assistant-setup/`. For a named profile or custom Hermes home, use manual placement below. For an exact v1.0.0 snapshot rather than the repository's current version, use the release ZIP.

**Default profile without `npx`:**

```bash
git clone https://github.com/tylahfam97/ai-assistant-setup.git ~/.hermes/skills/ai-assistant-setup
hermes skills list
```

`ai-assistant-setup` should appear in the list.

**Without git:** download `ai-assistant-setup-1.0.0.zip` from this repository's [Releases](https://github.com/tylahfam97/ai-assistant-setup/releases). It unzips to an `ai-assistant-setup/` folder; move that folder into `~/.hermes/skills/`. GitHub's green **Code > Download ZIP** button works too, but its folder is called `ai-assistant-setup-main`, so rename it to `ai-assistant-setup`.

**A named profile.** Every profile has its own skills folder:

```bash
git clone https://github.com/tylahfam97/ai-assistant-setup.git ~/.hermes/profiles/<profile>/skills/ai-assistant-setup
hermes -p <profile> skills list
```

**One project only.** Copy the folder into the repo at `.hermes/skills/ai-assistant-setup/` (or `.agents/skills/ai-assistant-setup/`, the cross-tool location), then trust the repo once from inside it:

```bash
hermes skills trust
```

Hermes won't load project skills from an untrusted repo, and it scans them before they enter the index. Inside that repo, a project skill wins over a profile skill with the same name.

**Every profile from one copy.** Put the folder in a shared directory and list it under `skills.external_dirs` in each profile's `config.yaml`:

```yaml
skills:
  external_dirs:
    - ~/.agents/skills
```

A local copy with the same name shadows the shared one.

## Run it

Open a new session in the profile whose agent will follow the rulebook, then type:

```text
/ai-assistant-setup
```

That works from the CLI, the TUI or a connected messaging platform. The first reply is a short opening and question 1.

Other ways in:

- `hermes -s ai-assistant-setup` preloads the skill at launch. Then ask for help setting up your assistant.
- `hermes -p <profile>` first, for a named profile.
- With the skill installed, the agent may pick it up on its own when you ask for help setting up your AI assistant. The slash command is the sure route.

## Put the rulebook where Hermes reads it

The interview ends with the rulebook in one copyable block. The skill doesn't write it anywhere. Paste it yourself, or ask the agent to save it; the skill tells the agent to add below what a file already holds, never replace it, and show you the change first.

| Scope | Where it goes |
|---|---|
| Every session in a profile | The end of that profile's `SOUL.md`: `~/.hermes/SOUL.md` for the default profile, `~/.hermes/profiles/<profile>/SOUL.md` for a named one. Hermes reads `SOUL.md` from the profile home only, never from the working directory. It takes effect from the next session. |
| One project | `AGENTS.md` in the folder you start Hermes from. Inside a git repo, Hermes also reads the `AGENTS.md` files from the repo root down to that folder. |

The skill's own hand-over names `~/.hermes/SOUL.md`. On a named profile, use that profile's `SOUL.md` instead.

Things worth knowing before you paste:

- Hermes loads the first project context type it finds: `.hermes.md` or `HERMES.md`, the `AGENTS.md` chain (with `AGENTS.override.md` taking priority in each folder), `CLAUDE.md`, then Cursor rules. If your project already uses an earlier context type, add the rulebook there.
- Context files are scanned for prompt-injection patterns. A hit blocks an `AGENTS.md` outright. A hit in your own `SOUL.md` still loads, with a warning. Oversized files get truncated. The rulebook is written as plain rules under 150 lines, with no wording about earlier instructions or system prompts, to stay clear of both.
- Hermes keeps its own memory and may save what it hears into `USER.md` or `MEMORY.md`. This skill doesn't ask for that or stop it. To get the Part 1 facts into `USER.md`, ask the agent to remember them.

## What it does not do

The rulebook is instructions your agent reads. It is not a lock. Pasted into `SOUL.md` or `AGENTS.md`, an "ask first" line works when the model follows it, and nothing in the file stops a tool call by itself. A rule that has to hold every time needs a control outside the prompt. This skill doesn't build one.

Its own steps produce text in the conversation and nothing else. It creates, edits and deletes no files, changes no settings, runs no commands and looks nothing up online.

It has no steps for the stages after the rulebook:

- connecting the agent to mail, calendar, CRM or files
- which accounts it uses, and who holds them
- approval steps that can't be skipped
- running on its own, with nobody starting it (cron included)
- watching it and recovering when a job fails
- more than one agent

The map names these stages so you can see where you are. Ask the agent about any of them and it answers as it would without the skill.

## What the skill adds to its output

Two lines of attribution, both in plain sight:

- The rulebook's last line is a credit naming the skill and its author, Chrysis Networks, with a link.
- The map ends with one short note from the author about help with the later stages, with two links. It shows once per map. Corrections to the rulebook don't print it again, and nothing promotional appears during the interview.

## Files

| File | What it's for |
|---|---|
| `SKILL.md` | The skill: interview, rulebook template, checks, map. |
| `references/proof-checks.md` | Read while writing Part 3. For each kind of work: what "done" means, the cheapest check that could fail and what a false pass looks like. |
| `references/field-notes.md` | Examples tied to each part, for when the owner asks why a rule exists. |
| `LICENSE.txt` | Terms of use. |
| `README.md` | This page. The release ZIP carries a shorter README of its own. |

## Claude Code and Claude.ai

- **Claude Code:** place the folder at `~/.claude/skills/ai-assistant-setup/`. `/skills` lists it and `/ai-assistant-setup` starts it. The rulebook goes in `./CLAUDE.md` or `./.claude/CLAUDE.md` for one folder, or `~/.claude/CLAUDE.md` for every folder. If the file exists, add the rulebook below what's there.
- **Claude.ai or desktop:** upload the release ZIP under **Customize > Skills > Upload a skill**, with code execution and file creation switched on. Paste the rulebook into a Project with **Set project instructions** so every chat in that project uses it.

## Sharing

Free to use, at work and on client projects too. Please don't re-upload, mirror, resell or repackage these files; [LICENSE.txt](LICENSE.txt) has the terms. To pass the skill on, share the page link at the top of this README.

The rulebook you write with it is yours to keep, change and share. Hand it to the next person who sets up an agent for the same business.
