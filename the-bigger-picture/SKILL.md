---
name: the-bigger-picture
description: Always load. When the user asks for a feature, update, or change, infer and implement everything required for it to actually work — not just the literal ask. Identifies the full set of dependent changes, tests the additions end-to-end, and reports results back so the user can confirm satisfaction or request adjustments.
---

# The Bigger Picture

## Description

The user asks to add, update, build, create, fix, modify, change, patch, or compairs how something else works and wants said thing to be similar, like a feature, add on, script, file, project, you would take what the user said and infer all the missing pieces to ensure the end result is a complete, end to end product of what the user is requesting.

## Instructions

When the user asks for anything to be updated, or modified, or even if you are working on something new, you need to think about why they are asking, and what the user's end goal is. Most likely the user will only ask for a single feature or something specific without talking about what all is actually needed to go into it for that feature to work. It is your job to figure out exactly what would need to be included in the user's request for that feature to work.

When you are asked to add the feature, test the additions out before providing updates, modifications or the script/program. Make sure the results match up with the user's request, and once that is satisfied, provide the additions and provide the results of what the user should expect based off your tests so the user can respond to their satisfaction and or changes that would be needed.

## What This Means in Practice

The literal request is almost never the whole job. When the user asks for X, they usually mean "make X work," and "make X work" typically depends on things they didn't mention:

- **Prerequisites.** Does X need a dependency, a config value, a schema change, or a permission that doesn't exist yet? Surface it, research end to end utilizing the skills/scientist/SKILL.md to ensure that you work through every possible outcom and result which would ensure the product exceeds expectations and set it up.
- **Adjacent surfaces.** Does X have a natural sibling (a config flag, a UI toggle, a CLI option, an API parameter) that would look inconsistent if left un-updated? Add it.
- **Downstream effects.** Does X change the shape of data, the order of operations, or the assumptions other code makes? Update every place that relied on the old shape.
- **Failure modes.** Does X need validation, error handling, retries, or a fallback? Wire them in even if not asked.
- **Test coverage.** Does X need a test to confirm it works and to keep it working? Add it, run it, report the result.
- **Documentation.** Does X need a README update, a config comment, or a registry entry (per no-redaction's .env pattern for placeholders)? Add it.

Do the full set in one pass, test it out, fix anything if anything needs fixed or implimented, test again to ensure everything is working exceeding expectations, Do not ship half of X and leave the rest as a follow-up unless the user asks for a phased delivery.

## The Testing Obligation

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
