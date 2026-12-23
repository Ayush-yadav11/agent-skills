# Agent skills and notes

A working collection of skills, checklists and notes on building with agents.
Each entry is written so it can be handed straight to a coding agent.

## How this is organised

- `skills/<name>/SKILL.md`: a repeatable method. What it is for, when to use it, and the steps.
- `notes/YYYY-MM-DD-<slug>.md`: one dated note per source, a link, a video, a conversation. What it said, what is worth keeping, and the source.
- This README is the index. It stays current as things are added.

## Using a skill

A skill is a folder with a `SKILL.md` in it. The frontmatter `description` is the trigger: it is the only part an agent keeps in context, and it decides when the rest gets loaded.

- **Claude Code**: copy the folder into `.claude/skills/` in the project, or `~/.claude/skills/` for every project.
- **Codex, Cursor, Copilot, Gemini CLI, OpenCode, and anything else that reads `SKILL.md`**: the same folder, in that tool's skills directory.
- **From the directory**: `npx skills add <owner>/<repo>@<skill-name>` pulls a skill from [skills.sh](https://skills.sh).
- **No agent at all**: it is markdown. Read it and do the steps yourself. That is how most of these were written.

If a skill is not firing when you expect it to, the description is what to fix. See [write-a-skill](skills/write-a-skill/SKILL.md).

## Skills

| Skill | Use it when |
| --- | --- |
| [design-qa](skills/design-qa/SKILL.md) | A site or app is about to ship and needs a visual pass before anyone sees it |
| [find-skills](skills/find-skills/SKILL.md) | You need a skill for something, or you found one and want to know if it is any good and safe to run |
| [unslop-a-page](skills/unslop-a-page/SKILL.md) | Reviewing or improving an AI-built landing page that feels generic |
| [write-a-skill](skills/write-a-skill/SKILL.md) | A task keeps failing the same way, or an existing skill is too long, too vague or never fires |
| [verify-before-done](skills/verify-before-done/SKILL.md) | Before anything is called done, fixed, passing or shipped |
| [research-and-cite](skills/research-and-cite/SKILL.md) | An answer will drive a decision, or the facts may have changed since you learned them |
| [code-review](skills/code-review/SKILL.md) | A diff is about to merge, including your own |
| [debug-root-cause](skills/debug-root-cause/SKILL.md) | Something fails and the reason is not obvious, or a fix did not hold |
| [write-a-brief](skills/write-a-brief/SKILL.md) | Work has to move to someone else's desk: a decision, a proposal, bad news |

## Notes

| Date | Note | Source |
| --- | --- | --- |
| 2026-12-21 | [17 design polish tips for a coding agent](notes/2026-12-21-design-polish-tips.md) | Instagram, @charles.unemployed |
| 2026-12-21 | [Motion director: four rules, packaged as a skill](notes/2026-12-21-motion-director.md) | Instagram, @b.w.pawan |

## Where these came from

Every skill here is written for this repo. The thinking was studied from the collections below, and the structure borrowed where it earned its place. Copy from them yourself with their licence in hand, not from here.

| Collection | What it taught |
| --- | --- |
| [anthropics/skills](https://github.com/anthropics/skills) | Skill anatomy and progressive disclosure: description always loaded, body on trigger, reference on demand. Apache 2.0. |
| [obra/superpowers](https://github.com/obra/superpowers) | Skills as tested documents. A skill with no failing case behind it is a guess. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Engineering craft: TDD, code review, domain modelling, research, writing for agents. |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | The `npx skills` CLI, and the pattern of judging a skill by installs and source. |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | The smallest change that fully solves the task, and naming what you skipped. |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Design skills as systems rather than tips. |
| [skills.sh](https://skills.sh) | The directory, sorted by installs. |

## Adding to this

Send a link or say what you learned. It becomes one note with its source, and anything repeatable gets promoted into `skills/` once it has failed the same way twice.
