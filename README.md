# skills

Skills for everyday people who use AI agents to get things done.

These are [Agent Skills](https://skills.sh) — portable instruction bundles that teach an AI agent how to accomplish a task. Each skill describes *what* to do in capability terms, so an agent can load whatever tools it needs and follow along.

## Install

Install all skills from this repo:

```
npx skills add openaidom/skills
```

Or install a single skill:

```
npx skills add openaidom/skills --skill lost-or-stolen-item-finder
```

## Available skills

| Skill | What it does |
|-------|--------------|
| [lost-or-stolen-item-finder](skills/lost-or-stolen-item-finder/SKILL.md) | Locate a lost or stolen item listed for resale on second-hand marketplaces, maintaining a ranked leaderboard of candidates across sessions. |
| [flight-deal-monitoring](skills/flight-deal-monitoring/SKILL.md) | Continuously search, compare, and monitor flight prices, alerting on fare drops and recommending when to book. |
| [job-search](skills/job-search/SKILL.md) | Continuously discover, validate, rank and track job opportunities from your CV, including sources in your own country and field, and deliver cumulative reports. |
| [job-application](skills/job-application/SKILL.md) | Prepare, submit and track job applications from your CV and chosen vacancies, asking for your approval before submitting. |
| [raw-text-to-bitwarden-csv-converter](skills/raw-text-to-bitwarden-csv-converter/SKILL.md) | Convert raw text containing credentials into the CSV format required for importing into Bitwarden. |

## Writing skills

How the skills here are laid out. Other skill collections can follow the same shape.

- **The description is the index line.** Many agents see only the name and description of a skill until they need it. Say what the skill does and when to use it, in the first sentence or two (keep it under 300 characters).
- **Procedure first.** After the title and one or two lines of purpose, a short numbered procedure. Each step says what it needs: a section of the same file or a file in `references/`. Write steps that can be checked (what to read, what to save, in which order), not only goals.
- **Headings locate sections.** Use `#` headings (not underlines), one short line each, so a reader can open one section instead of the whole file.
- **Detail in `references/`.** Put long tables, questions asked once and rarely used rules in `references/*.md` and name them in the step that needs them. Keep the rules that apply in every run in `SKILL.md`.

## Declaring requirements (`metadata.requires`)

A skill names what it needs from its host in the frontmatter, as platform-neutral words. A platform that understands the words can supply the missing capabilities when the skill is installed. A platform that does not simply ignores them, which is why the skill text still describes each need in prose.

```yaml
---
name: job-search
description: ...
metadata:
  requires: task-continuity, filesystem, web-research, messaging, durable-storage
---
```

- Use the nested `metadata:` block. Values are strings, so write several words as a comma-separated list. The inline `{ ... }` form is not supported.
- Declare only what the skill's own text needs. Keep the prose.
- Words are lowercase and hyphenated. A word a platform does not know is ignored, so a typo silently asks for nothing.

| Word | The skill can... |
|------|------------------|
| `task-continuity` | wake itself on a schedule and resume from saved state |
| `filesystem` | read and write files in its workspace |
| `durable-storage` | keep records that survive a restart |
| `messaging` | message the user in the platform |
| `email` | send email through the user's linked mailbox |
| `web-research` | search the web, read pages, make HTTP requests and read documents |
| `web-automation` | drive a real browser: click, fill forms, read script-rendered pages |
| `code-execution` | run code or shell commands in a sandbox (declare it only when the skill truly needs it) |
| `trading` | trade through an external trading backend (documents the need; a platform does not assign it) |

New words are added here, once, and in the platform that understands them. Other skill collections link to this section instead of copying it.

## License

[MIT](LICENSE)
