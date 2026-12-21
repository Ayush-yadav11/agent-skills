---
name: code-review
description: "Review a diff before it merges, including your own. Use when a PR is opened, when someone asks for a review, or when a change is about to land on a branch other people depend on."
---

# Code review

The job is to find what the tests do not cover, before a user does. Not to rewrite the change, not to demonstrate taste, not to approve politely.

Order of work: correctness, then blast radius, then readability, then style. Stop at the first level with a blocking problem and say so. There is no point reviewing formatting in code that loses data.

## 1. Read the change in context

A diff alone lies. Open the files it touches, and the callers of anything whose signature changed.

```bash
git diff main...HEAD --stat
git diff main...HEAD
grep -rn "theFunction(" --include='*.ts' .
```

You are looking for what the diff does not show: the caller now passing the wrong shape, the config that no longer matches, the test that still asserts the old behaviour.

## 2. Ask the questions tests usually miss

Run these against the changed lines:

- **Empty, null, zero, one.** What happens on the first run, when the list is empty, when the value is missing?
- **Twice.** What if this is called again, retried, or double-clicked? Is it idempotent, or does it duplicate?
- **Halfway.** What if it fails in the middle? Is there a half-written state, and does anything clean it up?
- **Loudly.** Does it fail visibly, or swallow the error and return something plausible?
- **At scale.** Ten thousand rows instead of ten. A slow call inside a loop inside a loop.
- **Time.** Timezones, daylight saving, dates parsed from strings, "today" computed in the wrong place.
- **Money.** Floating point, rounding, currency, the tax applied after the discount.
- **Access.** Who can call this, with what, and what happens when they should not be able to.
- **Secrets.** A key in the diff, a token in a log line, a password in a fixture.
- **Migrations.** Reversible, and does it lock a table that is in use.

## 3. Review the tests as hard as the code

- Do they test behaviour, or the implementation's current shape?
- Would they fail if the change were reverted? If not, they prove nothing.
- Is the interesting case tested, or only the happy path?
- Is anything mocked so heavily that the test passes regardless?

A change with tests that cannot fail is a change with no tests.

## 4. Classify what you find

Every comment gets one of three labels, and the label is the useful part:

- **Blocking**: this is wrong, unsafe, or breaks something. Say what breaks.
- **Should fix**: correct but fragile, or it will cost someone time later.
- **Nit**: preference. Say it once, then let it go.

Unlabelled comments read as blocking, and a review full of nits reads as a rejection. Be explicit so the author knows what to act on.

## 5. Write the review

- Lead with the verdict and the reason: "One blocking issue: the retry path double-charges."
- Point at the line, say what happens, say what you would do instead. One sentence each.
- Ask a question when you are unsure rather than asserting. "Is this reachable when the user is signed out?" invites an answer. "This is wrong" starts a fight.
- Say what you checked. "I read the migration and the two callers; I did not run it" is honest and useful.
- If you found nothing, say what you verified. "No blocking issues; I checked the error paths and the two callers" is a review. "LGTM" is a shrug.

Do not rewrite the code inside the review. The author owns the change; you own the finding.

## 6. Reviewing your own work

Wait until you cannot remember writing it, or read it as if a stranger had. Then run the same list. The failures you miss are the ones you already decided were fine.
