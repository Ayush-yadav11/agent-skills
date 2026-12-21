---
name: verify-before-done
description: "Check that work actually worked before saying it did. Use before reporting anything as done, fixed, passing or shipped, and when you are about to trust someone else's claim that it is."
---

# Verify before done

The most expensive sentence an agent can write is "done" when it is not. Everything downstream trusts it: the next task, the person who stops checking, the deploy.

One rule carries the rest: **no claim about the state of the work without evidence produced in this run.**

## The gate

Before any sentence that says the work is finished, passing, fixed, live or ready:

1. **Name the check.** What single observation would prove this claim?
2. **Run it.** Now, in full. Not a smaller version of it.
3. **Read the output.** The whole thing, including the exit code and the count of failures.
4. **Compare.** Does the output say what you are about to say?
5. **Then speak.** If the check failed, the sentence changes. The check does not.

If you cannot name a check, you do not have a claim. You have an attempt. Say that instead.

## What proves what

| Claim | Proves it | Does not prove it |
| --- | --- | --- |
| Tests pass | Test output, 0 failures | A previous run, or the tests looking fine |
| Build works | The build command, exit 0 | A linter passing |
| Bug fixed | The original symptom, tested | The code changing |
| Page works | The page, loaded, with the thing on it visible | The file existing, or a 200 response |
| File delivered | The link opening the right item | The upload returning success |
| Message sent | It in the sent folder, to the right recipient | The compose window accepting it |
| Requirement met | Each requirement, ticked off one by one | Tests passing |
| Someone else's work is done | The diff, read | Their report saying so |

The last two are where most bad news comes from. Tests passing is not the same as the thing that was asked for, and an agent's success report is a claim, not evidence.

## Words that mean you have not checked

"Should", "probably", "seems to", "looks right", "I believe", "that should fix it". Each one is a claim with the evidence removed. Either run the check or drop the word.

Watch for the quieter versions too: reporting the first passing subset as the whole, counting a lint pass as a build, treating "no error printed" as success when the command never ran, and trusting a cached result from before the change.

## For work that is not code

The same gate, different checks.

- **A document**: open it and look at the rendered page, not the source. Are the headings where you meant, is the table readable, does the last line exist?
- **A number**: recompute it a second way. If the two disagree, neither is right yet.
- **A file**: open it from the path you are about to give someone, not the one in your working directory.
- **A claim about the world**: the source that owns the fact, read now, not your memory of it.

## When it fails

Say it failed, with the actual output. "Two of the three checks pass; the migration fails on the second run with a duplicate key" is worth more than a paragraph of optimism. Then say what you are doing about it, or that you are stuck.

A reported failure costs one round. An unreported one costs the trust that made the report worth reading.
