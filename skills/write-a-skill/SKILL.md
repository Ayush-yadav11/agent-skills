---
name: write-a-skill
description: "Write or repair a skill an agent will follow. Use when a task keeps failing the same way, when someone says turn this into a skill, or when an existing skill is too long, too vague or never fires."
---

# Write a skill

A skill is a procedure an agent runs when a task matches. It is not an essay about a topic, and not a summary of a conversation. If the agent cannot act differently after reading it, it is not a skill.

## Start from a failure

Do not start from a topic. Start from something that went wrong.

Run the task without the skill. Write down where the agent went wrong, in its own words: it guessed instead of checking, it stopped at the first green test, it produced a wall of text where a table was needed. That list is your outline. Every line of the skill answers one of those failures.

A skill written from a topic reads like documentation. A skill written from a failure reads like a correction, and corrections change behaviour.

## The frontmatter does the triggering

```yaml
---
name: code-review
description: "Review a diff before it merges. Use when a PR is opened, when someone asks for a review, or when you are about to merge your own change."
---
```

Two fields, both required.

- **name**: lowercase, hyphens, matching the folder.
- **description**: when to use it, in the words a person would use. This is the only part always in context, so it earns more care than the body.

Rules for the description:

- Say when, not what. "Use when a PR is opened" fires. "A comprehensive guide to reviewing code" does not.
- List the distinct situations that should trigger it. Not synonyms for one situation.
- Leave the method out. An agent that reads a summary in the description will follow the summary and skip the skill.
- Slightly pushy is correct. Agents under-trigger skills, so a description that names the situations beats a modest one.

## Shape

```
skill-name/
  SKILL.md          the procedure, under about 500 lines
  references/       material only some runs need
  scripts/          deterministic steps, if any
```

The body is steps in order, each with a completion criterion: the condition that tells the agent the step is done. Reference material that only some runs reach goes in `references/` behind a pointer line, so it costs nothing until it is needed.

Keep one meaning in one place. Two copies drift, and the agent follows whichever it read first.

## Write it so it cannot be misread

- **Positive instructions.** "Write one-line comments" beats "don't write long comments", because naming the bad behaviour makes it more available, not less.
- **Numbers where you have them.** "Under 500 lines", "at 1,000 rows", "within 200ms" beat "concise" and "fast".
- **A completion criterion per step.** "Every caller checked" is a bar the agent can clear or fail. "Understand the code" is not.
- **The gotcha, not the obvious.** Skip what a competent agent does anyway. Spend the lines on what only comes from having done it.
- **One worked example**, real and complete, over five fragments. Show the input and the output.

## Cut

Read every line and ask: would the agent do something different because of this line? If not, delete the whole line, not some of its words.

The failure mode is sediment: layers of reasonable-sounding text that nobody dares remove. A 60-line skill that fires and is obeyed beats a 400-line one that gets skimmed.

## Test it

1. Run the same task again, with the skill in place. Compare against your notes from the failure run. Different behaviour, or the skill is decoration.
2. Read it as a lazy agent would. Where could you skim, guess, or stop early? Tighten that line.
3. Read it as a hostile agent would. Where could you follow the letter and miss the point? Close that with a specific instruction.
4. Give it to a fresh session. If it needs you in the room to work, it is incomplete.

## Ship it

Folder name equals skill name. One commit per skill, message saying what failure it prevents. If it came from someone else's idea, credit them in a line at the top and check the licence.

Then leave it alone until it fails again. A skill edited without a failure to fix is a skill edited blind.
