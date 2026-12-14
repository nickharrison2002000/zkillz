---
name: poc
description: Verify and document a confirmed vulnerability as a reproducible, impact-demonstrating proof of concept executed on the production endpoint. Load only after a vulnerability has been confirmed on a local test environment or production. Covers actor-boundary verification with self-owned attacker/victim accounts, minimal-payload isolation, complete request/response capture, and file-based PoC storage.
---

# POC: Vulnerability Proof of Concept Verification & Documentation

Load this skill after a vulnerability has been **confirmed** (on a local test environment or on production) and you need to:

- Produce a working proof of concept on production endpoint
- Validate the steps that led to its discovery
- The final result from this skill will end up as a the raw, non redacted, copy paste ready commands that can be copy and pasted by the triager to fully reproduce the vulnerability.
- After you create the POC, before it gets submitted, you must test your POC out, exactly as you have it written. it must produce the vulnerabilty that you are submitting, if it does not, fix the POC by including whatever you missed, and redue those steps until you confirmed that the poc can be copied by anyone, pasted, and the finale result is the the exploit getting triggered. 

This skill ensures every confirmed vulnerability has a reproducible, proof of concept.

- After the POC is complete, you must now prove exploitability by demonstrating step by step what an attacker does, what the victim does, a clear distinction between the two and to ensure its realistic and most importantly proves impact. the vulnerability must hold weight to it.

## When This Skill Activates

- **Trigger condition:** a vulnerability has already been confirmed on a local test environment OR on production. If you only have a hypothesis or an unconfirmed anomaly, go back to the scientist skill — do not start a PoC.
- **Production requirement:** once the PoC is initiated, the final proof of concept **must be executed against the production endpoint**. This is a hard requirement from our HackerOne programs: dev teams deny reports that do not show a working PoC run on their production environment. A PoC that only ran locally is a draft, not a submission artifact.

## Production Safety Rules (non-negotiable)

A production PoC must demonstrate impact without causing disruption and without touching anyone outside the test. These rules are absolute:

1. **Self-owned accounts when there is a victim that involves a victim account is needed.** The attacker and the victim are both accounts created and controlled by you or the user for this test. You own both sides of every exchange. Registration data (emails, usernames) must make their test purpose obvious (e.g., `poc-test-attacker@…`, `poc-test-victim@…`).
2. **Never target a real customer's account — under any circumstance.** No real customer account, data, session, inbox, or notification stream may be touched, modified, viewed, or used as a victim, and no payload may be delivered to any account you or the user does not own. If the vulnerability class makes it impossible to demonstrate impact without involving another real account (e.g., you cannot self-target), stop and document the limitation; do not improvise.
3. **No disruption.** No denial-of-service, no bulk or automated high-volume requests, no resource exhaustion, no data destruction or mutation beyond your own test accounts, no spam. Keep request volume minimal, this does not mean to lower the qulity of your attacks, you can come up with the most intricuit attack ever, just so as long as its against an account that is owned and or opperated by you, either created by, or provided full access to — a PoC demonstrates impact, it does not stress the service.
4. **No interaction with real customers.** No emails, messages, notifications, or content of any kind may reach a real user. Where the vulnerable feature broadcasts or shares content, scope every payload so only your own victim account can receive it.
5. **Containment check before every run.** Before executing on production, state explicitly which accounts, resources, and data the run will touch. If anything in that list is not owned by you, then just make the changes needed to ensure it does before you run the tests/POC. 
6. **The POC skill must be ran against the targets production endpoint, and if your POC ends up unsuccesfull, then you can make your tweaks to your script and you can re run the test on the production endpoint.

## Core Principle

Only successful, verified exploitation data is stored or reported. Failed attempts, non-working payloads, and dead-end paths must not be stored as report evidence or included in POC documentation. The report and POC are based solely on the final successful demonstration run against the production endpoint.

Earlier successful tests may be used only to discover the route; they are not independently reported. Once the final production POC run is verified, that run's exact request, response, actors, and demonstrated impact become the sole record of the exploit.

## Workflow

### Phase 0: Chain-Closure Verification (mandatory, before any documentation)

**Identify the actor model**

Determine whether the vulnerability has a distinct victim role. If it does, create and control a separate victim account (and any separate attacker account required) and use those accounts to demonstrate the complete exploit. This is mandatory whenever the exploit requires a second account. Never substitute a real customer's account.

If the vulnerability is inherently single-actor and has no distinct victim role, test it with the account or context it actually requires. Do not invent a second actor or classify a valid single-actor vulnerability as a self-exploit solely because it uses one account.

**Run the exploit end to end in ONE clean run**

For a vulnerability with a distinct victim role, run from the attacker's action through the victim's impact in a single uninterrupted production run using fresh directories/sessions. For an inherently single-actor vulnerability, run the complete exploit in its required account or context in one uninterrupted production run.

Every precondition must be realistic. If a distinct-victim chain depends on "the victim followed the attacker's instructions," it does not close; stop and record the boundary verdict (see the bug-classification skill's boundary gate, or document as a non-closing chain). A chain that only closes because the "victim" is the same person operating both roles outside the application does not count.

**Capture impact in the affected actor's context**

For a distinct-victim vulnerability, capture the victim's identity (marker files, received notifications, victim-side data — inside your own victim account) next to the victim's id/account, proving execution or delivery happened to that account, not merely the attacker's session. Since both accounts are yours, capture evidence from both sides: the attacker's action log and the victim-side state change. For a single-actor vulnerability, capture the demonstrated impact in the affected account or context and document why a separate victim account does not apply.

If the final impact step cannot be demonstrated on production — only inferred — the exploit is not verified. Do not document it as a submission candidate.

Only after Phase 0 passes, proceed to Phase 1.

### Phase 1: Vulnerability Verification

**Reproduce the Discovery**

- Re-execute the exact steps that initially identified the vulnerability against the targets production endpoint
- Use the same environment, configuration, and context
- Confirm the vulnerability triggers consistently against the targets production endpoint

**Isolate the Trigger**

- Identify the minimal working payload that exploits the vulnerability
- Strip away any unnecessary components
- Execute the isolated trigger against the production endpoint, and everywhere that involves a customer account, its mandatory that the account that is targeted is either created and owned by you or given access to an account to use as well as if second account is needed (ie: attacker account) (ie: victim account) 
- Capture the complete request and response (see Phase 3)
- Create the POC based off of what is absolutly needed to complete the attack from end to end. This will be a non document like POC, it will instead be a step by step (example: step 1: log in here ```https://www.[your target sign up page]```, step 2: navigate here ```https://www.[your target vulnerable page]```, step 3:  in the navigation bar place this payload ```[your payload]``` here ```https://www.[your target vulnerable page]```, step 4: run payload - ensure your navigation bar looks like this and press enter ```https://www.[your target vulnerable page]/[your payload]```, ***RESPONSE: ```[relevant parts of the response that prove your vulnerabilitys gate is fully closed]```
    - Your POC will arguably be completely different that the example provided, the example should just show some type of structure that demonstrates easily readable and easily to follow proof of concept style. improve upon those key points while you are creating your POC.

**Test Consistency**

- Execute the PoC multiple times as needed to ensure reliability, keeping volume minimal
- Test across different sessions/contexts if applicable
- Document any conditions required for successful exploitation

### Phase 2: Step Validation

**Trace the Discovery Path**

- Review how the vulnerability was originally found (scientist skill or other)
- Reconstruct the exact sequence of actions
- Identify which specific test, payload, or mutation triggered the vulnerability

**Verify Each Critical Step**

For each step in the discovery process:

- Confirm it was necessary to reach the vulnerability
- Remove redundant or unnecessary steps

### Phase 3: Complete Documentation (Successful Attempts Only)

Populate the mandatory template below. Before saving, self-validate against the checklist at the end of this skill — a PoC missing any required section, the `Status: confirmed` line, the `Vulnerability Type:` line, or a first line matching `# POC-{ID}` is not a valid artifact.

    # POC-{ID}

    Vulnerability Type: {RCE/SQLi/XSS/SSRF/CSRF/IDOR/SSTI/CRLF/...}
    Severity: {Critical/High/Medium/Low}
    Date Discovered: {YYYY-MM-DD}
    Date Verified: {YYYY-MM-DD}
    Status: confirmed
    Vulnerable endpoint: {location of the root vulnerable endpoint}
    Environment: production

    ---

    ## ENDPOINT
    URL: {FULL_URL}
    Method: {HTTP_METHOD}
    Type: {REST/GraphQL/WebSocket}
    Authentication: {Auth/Unauth, Role, Session state}
    Technology Stack: {Framework, Language, Server, Database}

    ---

    ## REQUEST
    Headers:
    {HEADER}: {VALUE}

    Body:
    {RAW_BODY}

    Parameters:
    {PARAM}={VALUE}

    Cookies:
    {COOKIE}={VALUE}

    Timing: {TIMESTAMP}

    Request Echo: {THE_EXACT_REQUEST_AS_SENT — the full command or raw HTTP request block, verbatim, nothing truncated}

    ---

    ## PAYLOAD
    Raw: {EXACT_PAYLOAD_BEFORE_ENCODING}
    Encoded: {PAYLOAD_AS_SENT}
    Type: {PAYLOAD_TYPE}
    Structure: {HOW_IT_WAS_CONSTRUCTED}
    Obfuscation: {ENCODING_APPLIED}

    ---

    ## RESPONSE
    Status: {HTTP_STATUS}
    Headers:
    {HEADER}: {VALUE}

    Body:
    {RAW_RESPONSE_BODY}

    Timing: {RESPONSE_TIME_MS}
    Behavior: {OBSERVED_BEHAVIOR proving the vulnerability}

    ---

    ## VULNERABILITY DETAILS
    Root Cause: {DESCRIPTION with file/line reference where known}
    Impact: {WHAT_AN_ATTACKER_CAN_DO — demonstrated, not theoretical}
    Affected Versions: {VERSIONS}
    Suggested Fix: {REMEDIATION}

    ---

    ## REPRODUCTION STEPS
    1. {STEP_1}
    2. {STEP_2}

    Repeatability: Executed {N} times with consistent results on {DATE}.

    ---

    ## TEST ACCOUNTS
    Attacker: {self-owned account identifier; if not applicable, state why}
    Victim: {self-owned account identifier; if no distinct victim role, state why not applicable}
    Real-customer contact: none

    ---

    ## DISCOVERY PATH
    Original Discovery Method: {SKILL/TOOL}
    Key Steps:
    1. {STEP}
    2. {STEP}

    Chain References: {POC IDs this chains with, or "none"}

The `Impact` field must describe demonstrated impact — what the run on production actually showed — not hypothetical impact. A PoC that cannot demonstrate impact is not finished.

### Phase 4: Data Handling

**Process the Final Demonstration**

Maintain only the successful final production POC run:

## Verification Checklist

Before finalizing a POC, confirm:

- [ ] Vulnerability was confirmed on a local test environment or production before this skill started
- [ ] The final PoC MUST be executed on the production endpoint
- [ ] If the vulnerability has a distinct victim role, attacker and victim are separate self-owned accounts created for this test; no real customer account, data, or notification was touched (attested in TEST ACCOUNTS). If it is single-actor, document the required test account/context and why a separate victim is not applicable.
- [ ] The run caused no disruption: no DoS, no bulk requests, no data mutation outside your own accounts
- [ ] The PoC demonstrates concrete impact, closes end to end, not just a technical trigger
- [ ] Vulnerability triggers consistently with the documented payload
- [ ] The minimal working payload is identified and documented
- [ ] All required conditions are documented (auth state, headers, context)
- [ ] Full request and response are captured (nothing truncated)
- [ ] The `Request Echo` field contains the complete sent request
- [ ] Sensitive data IS included in the report
- [ ] No failed attempts are stored or described
- [ ] POC is reproducible in copy paste format
- [ ] All metadata fields are populated
- [ ] `Vulnerability Type:` line is present
- [ ] All required section headers are present verbatim, including `TEST ACCOUNTS`
- [ ] After you finish your POC, in a fresh env. test your POC exactly as you have it written, follow only the exact steps that are included in your POC. Verify that by just following what was written in the POC fully completes the exploit end to end. this is what the triager will be testing against, it must complete end to end.

## Integration with Other Skills

**From any skill**

When any skill concludes there is a vulnerability and can demonstrate the full attack, invoke this skill:

→ Load poc skill
→ Provide: discovery path, endpoint details, successful payload
→ Execute: verification and documentation workflow, and a fully working POC tested against production.
→ Return: verified POC with complete documentation

**Boundary gate**

Apply the actor-boundary check to the vulnerability's actual actor model. When the exploit requires a distinct victim, verify the attacker-to-victim path using separate, self-owned accounts; if that path does not close, document it as a non-closing chain and do not claim demonstrated impact. When the vulnerability is inherently single-actor and has no distinct victim role, verify it in the required account or context without adding an artificial victim.

## Deliverables

When this skill completes, it produces:

**Verified POC Documentation (stored)**

- Complete technical details of the successful exploitation on production
- Unique POC identifier
- All metadata and context, including the TEST ACCOUNTS attestation

**Verification Report**

- Confirmation that the vulnerability is real
- Summary of verification steps taken, including the production run
- Any limitations or constraints on reproducibility

**Discovery Path Validation**

- Confirmation that the original discovery steps are valid
- Any corrections or clarifications to the discovery process

**Failed Attempts**

- Do not store failed attempts.
- Do not report failed attempts.
- Do not include failed payloads or dead-end paths in the POC or report.
- Use failed attempts only during testing to improve the final exploit, then discard them.

**Payload Library Entry**

- Appended your final POC to `/home/useradmin/projects/payload-library/payload-library.md` with the same poc that was submitted.

## Storage Format

POCs are stored one file per POC like `POC-{ID}-{TYPE}.md`. Before saving, verify against the checklist:

- All required sections present
- `Status: confirmed` present
- First line is `# POC-{ID}` with ID in `YYYYMMDD-NN` format
- No duplicate POC ID (check existing files in `pocs/`)

## Security Considerations

- Audit Trail: Maintain logs of of your tests that resulted in the final POC that gets sent to the triagers at hackerone, or other bug bounty projects
- Account Hygiene: Test accounts created for a PoC should be documented and, where the program requests it, disclosed in the report so the triager can correlate the activity

## Quick Reference

**When to Load POC Skill:**

- After a vulnerability has been confirmed on a local test environment or production
- When you need to create a reproducible, impact-demonstrating proof of concept on production
- When you need to document a verified vulnerability for reporting
- When another skill (e.g., scientist) identifies a confirmed vulnerability

**When NOT to Load POC Skill:**

- When you only have a hypothesis without any successful exploitation
- When a valid PoC would require touching any account or data you do not own — stop and document the limitation instead, then create an account to use or if working with someone ask them to create oe if you cant.

Remember: This skill is about verification and documentation of confirmed vulnerabilities only, executed on production with self-owned accounts only. If you cannot reproduce the vulnerability, return to the discovery skill (e.g., scientist) for further investigation. If you cannot demonstrate impact without involving a real customer, stop — that finding is documented with its limitation, never improvised.
