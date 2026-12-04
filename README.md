# AI Assistant Setup

[Website: AI Assistant Setup](https://chrysisnetworks.com/claude-skills/ai-assistant-setup)

[Download the skill ZIP from GitHub](https://github.com/tylahfam97/ai-assistant-setup/releases/tag/v1.0.0). The website download is not live yet.

By Chrysis Networks. Version 1.0.0, 2026-12-03.

An assistant that knows nothing about your business guesses. It can do things nobody allowed and call a job done when it isn't. You find out from a customer.

This skill asks you 12 questions, one at a time, then writes the rulebook your assistant reads before any work:

- Part 1: what it knows about the business.
- Part 2: what it may do on its own, what goes to a person first, and what it never does.
- Part 3: Proof of Done, how it proves work is done.
- Part 4: how it reports back.

Then comes a one-page map of what follows. Text only: it connects to nothing and changes nothing. "skip" or "not sure" is fine on any question; "write it" ends early. Do not paste passwords, keys or customer records.

Built for Claude, Claude Code and Hermes Agent.

## Install

- Claude.ai or desktop: Customize > Skills > "Upload a skill", choose the ZIP. Code execution and file creation must be on. Once it's listed and switched on, ask for help setting up your assistant.
- Claude Code: unzip so `~/.claude/skills/ai-assistant-setup/SKILL.md` exists. `/skills` lists it; `/ai-assistant-setup` starts it.
- Hermes Agent: unzip so `~/.hermes/skills/ai-assistant-setup/SKILL.md` exists. `hermes skills list` shows it; `/ai-assistant-setup` starts it.

## Where the rulebook goes

- Claude.ai: in a Project, "Set project instructions", paste, "Save instructions". Every chat in that project uses it. Pasted into one chat, it lasts for that chat only.
- Claude Code: `./CLAUDE.md` or `./.claude/CLAUDE.md` for one folder, `~/.claude/CLAUDE.md` for every folder. If the file exists, add the rulebook below what's there.
- Hermes Agent: the end of `~/.hermes/SOUL.md`, from the next session. Working in one folder, you may use `AGENTS.md` there instead; it loads only from the folder the agent starts in. `SOUL.md` is scanned for prompt-injection patterns and cut if too large, so the rulebook stays plain rules, under 150 lines.

## What this skill does not do

It has no steps for these stages after the rulebook:

- connecting the assistant to mail, calendar, CRM or files
- which accounts it uses, and who holds them
- approval steps that cannot be skipped
- running on its own, with nobody starting it
- watching it and recovering when it fails
- more than one assistant

The rulebook is instructions your assistant reads, not a lock. Making a rule impossible to skip is one of the stages above.

## Known limits

- A Hermes Agent keeps its own memory and may save what it hears into `USER.md` or `MEMORY.md`. This skill doesn't ask for that or stop it. `USER.md` is the agent's own file; for the Part 1 facts there, ask it to remember them.

## A note from us, once

At the end of the map, your assistant shows one short note from us, Chrysis Networks, the author, once per map. It says the stages above are work we do, with two links:

- Our page: https://chrysisnetworks.com/services/ai-enablement?utm_source=skill&utm_medium=referral&utm_campaign=skill-ai-assistant-setup&utm_content=readme
- A 15-minute call: https://calendly.com/tyler-chrysisnetworks/introduction

The rulebook ends with one credit line naming this skill and us, with a link.

## License

Free to use, at work and on client projects too. Don't republish, resell or redistribute these files; share the skill page instead. The rulebook you write is yours to keep, change and share. Full terms: LICENSE.txt.

Found a miss? Reply to the email that brought you this skill.
