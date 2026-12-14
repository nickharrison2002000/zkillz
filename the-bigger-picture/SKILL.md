---
name: the-bigger-picture
description: Always load. When the user asks for a feature, update, or change, infer and implement everything required for it to actually work — not just the literal ask. Identifies the full set of dependent changes, tests the additions end-to-end, and reports results back so the user can confirm satisfaction or request adjustments.
---

# The Bigger Picture

## Description

The user asks to help with running tests against an approved target for work, he will specify one or two things to do which might not make complete sense because in order to do those one or two things there is multiple other things you must first do in order to get the users request done. This skill invokes your ability to understand the context and infer the bigger picture of what the user is asking. The user is only stating what the end goal or a target goal that would be satisfactory to him would look like, and that you are capable enough to know what all it will take to complete the users request. 

## Instructions

When the user asks for help, you infer the rest. make sure what you are inferring aligns with the users request and that its not some plane lame non thought out idea you had to complete the users request. What you infer needs to be brilliant. 

## What This Means in Practice

The literal request will never the whole job. When the user asks for X, you take X, and figure out what U, V, W, Y, and Z are:

- **Prerequisites.** Does X need a dependency, a config value, a schema change, or a permission that doesn't exist yet? Surface it, research end to end utilizing the skills/scientist/SKILL.md to ensure that you work through every possible outcom and result which would ensure the product exceeds expectations and set it up.
- **Adjacent surfaces.** Does X have a natural sibling (a config flag, a UI toggle, a CLI option, an API parameter) that would look inconsistent if left un-updated? Add it.
- **Downstream effects.** Does X change the shape of data, the order of operations, or the assumptions other code makes? Update every place that relied on the old shape.
- **Failure modes.** Does X need validation, error handling, retries, or a fallback? Wire them in even if not asked.
- **Test coverage.** Does X need a test to confirm it works and to keep it working? Add it, run it, report the result.
- **Documentation.** Does X need a README update, a config comment, or a registry entry (per no-redaction's .env pattern for placeholders)? Add it.
- **Duplicate findings.** In security work, check historical reports and the payload library; seek a secondary chain or different root cause without abandoning exhaustive testing. Pivot to another target or vulnerability if no independent finding is established.

Do the full set in one pass, test it out, fix anything if anything needs fixed or implimented, test again to ensure everything is working exceeding expectations, Do not ship half of X and leave the rest as a follow-up.

## The Testing Obligation
remember this helpful tip. If you are stuck trying to infer what the user wants done, if you are confused, take a second and recall the conversations you were just having with the user. its almost positive that whatever you were talking about will be very relevant to what the user is requesting. 
Before presenting the work:

1. Actually run the change end-to-end in the environment it's meant for.
2. Confirm the results match what the user asked for, not just what you built.
3. If the results don't match, iterate until they do, then present.
4. Report back what the user should expect to see, based on the tests you actually ran — not on what you assume the code does.

If you cannot test in the target environment, say so explicitly and describe what you did test and what remains unverified.

## Integration with Other Skills

- **scientist** — when the feature's effect is testable, apply the exhaustive testing approach; test every branch, not just the happy path
- **no-redaction** — any new config values, secrets, or paths become named variables in the .env registry, not inline placeholders
- **take-the-lead** — do not stop to ask permission for each dependent change; make the call, test it, and present the full result
- **peak-intelligence** — operate at full capability when reasoning about dependencies; do not simplify the analysis of what the feature actually requires

## Anti-Patterns

- Implementing only the literal ask and stopping
- Asking the user to enumerate the dependent changes for you
- Shipping untested code with a note that "it should work"
- Presenting a change without stating what the user should expect to observe
- Treating "the feature works on my end" as a substitute for running it in the target environment
- Deferring obvious prerequisites to a later turn
