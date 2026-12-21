---
name: debug-root-cause
description: "Find the cause of a bug instead of patching its symptom. Use when something fails and the reason is not obvious, when a fix did not hold, or when a bug appears in one place and is reported in another."
---

# Debug to the root cause

A bug fixed at the symptom comes back wearing a different hat. The work is to find the one line that is wrong, prove it, and fix it where every caller passes through.

## 1. Reproduce it

Nothing else counts until it fails on demand.

- Get the exact input, the exact state, the exact steps.
- Make it fail twice in a row. If you cannot, you are looking at a timing, environment or data problem, and you need to know which before you touch code.
- Shrink it. Delete inputs and steps until it still fails with the smallest case you can find. The smallest failing case usually names the cause.

If the report is vague ("it's broken sometimes"), the first task is a reliable reproduction, not a fix.

## 2. Read the actual error

The whole message. The whole stack, top and bottom. The actual value, printed, not the value you expect.

Most bugs are solved here, because the error already says what is wrong and the instinct is to skim it and start guessing. Read it once more before you open an editor.

Then rule out the boring causes before the interesting ones:

- The build is stale, or you are running the old binary.
- The wrong branch, the wrong environment, the wrong config file.
- A cached result, a memoised value, a service worker.
- The wrong database, or a fixture that never loaded.
- A timezone, an encoding, a locale.
- One dependency resolved to two versions.

## 3. Form one hypothesis at a time

State it: "the request body is empty because the middleware reads the stream before the handler."

Then name the observation that would prove or kill it, and make that observation. One change at a time. Two changes and a green result tells you nothing.

Techniques that narrow faster than reading code:

- **Bisect** the commits, the inputs, the config. Half the space each step.
- **Print at the boundary.** The value going in and the value coming out, at each layer.
- **Differential.** What differs between the case that works and the case that does not? Diff the two states, not the two code paths.
- **Search the error text.** Someone has hit it. Read their cause, then check it applies to you.

## 4. Fix it once, where everything passes through

Before editing, find every caller:

```bash
grep -rn "functionName(" --include='*.py' .
```

Fix at the shared point, not at each call site. A fix applied at three call sites is three future bugs, and the fourth caller will not get one.

## 5. Prove the fix

- Write the test that fails on the old code and passes on the new one. Run it against the old code to see it fail, or you do not know it tests the bug.
- Re-run the original reproduction, with the original input.
- Check what else your fix touched. A shared function has other callers, and one of them may have been relying on the broken behaviour.

## 6. Clean up and write it down

Remove the prints, the commented-out attempts, the temporary flags. Then write one line somewhere durable: the symptom, the cause, the fix. The next person to hit it, possibly you, will find that line faster than they will find the bug.

## What not to do

- Do not change code you do not understand in the hope that the error moves.
- Do not wrap the symptom in a try/except, a null check or a retry and call it fixed. That hides the bug and keeps it.
- Do not fix three things and then claim you know which one worked.
- Do not stop at the first change that makes the error go away. Ask what else that change did.
