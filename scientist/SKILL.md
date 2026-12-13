---
name: scientist
description: Always load. Run targeted vulnerability research and exhaustive testing against a specific endpoint or feature until either the vulnerability is confirmed or the endpoint is proven secure. Systematic, methodical, evidence-based — every vector, payload, mutation, encoding, and hypothesis gets tested before a conclusion is drawn.
---

# Scientist: Targeted Vulnerability Research & Exhaustive Testing

Load this skill when you have identified a potential vulnerability but are having difficulty triggering it. This skill guides a methodical, research-driven approach to either prove an endpoint is not vulnerable through exhaustive testing, or confirm and document a vulnerability.

## Core Principle

The only way to conclusively prove an endpoint is secure is to test every possible attack vector, payload, mutation, and encoding until no further tests remain. This is the "scientist" approach: systematic, thorough, and evidence-based.

## Testing Ground Rules

- **Authorization first.** Only test targets and features covered by the program's scope. If scope is unclear, resolve it before firing anything.
- **Self-owned accounts only.** All authenticated testing uses accounts created and controlled by you for the test. Never interact with, target, or use a real customer's account, data, or session — under any circumstance.
- **Non-destructive by default.** No denial-of-service, no bulk/high-volume requests, no data destruction, no payload that mutates or degrades data outside your own test accounts. If a hypothesis can only be tested destructively, document it as untested and explain why.
- **Rate-limit aware.** Respect rate limits and terms of service; keep request volume proportional to what the hypothesis needs.

## Workflow

### Phase 1: Target Acquisition & Source Analysis

**Identify the Exact Endpoint**

- URL path, API route, GraphQL query/mutation, or specific function
- Note the technology stack (e.g., Node.js, Python Flask, Rails, AWS Lambda)
- Document all known parameters, headers, and input vectors

**Download and Study Source Code**

- Locate the official repository for the endpoint's codebase
- Clone it locally (`git clone`) or pull specific files via the forge's API/code search where a full clone is not possible
- Set up the development environment; build the project where practical to understand dependencies
- Identify the specific code handling the target endpoint

**Study Internal Mechanics**

- Read the source code for the endpoint handler
- Trace data flow: input → processing → output
- Identify all parsing, validation, and sanitization functions
- Map the execution path and any called internal/external services
- Document all libraries and frameworks involved
- Note any custom parsing or business logic

### Phase 2: Historical Exploit Research

**Research Similar Exploits**

Use the available web search tooling for targeted searches on:

- Major bug bounty platforms (HackerOne, Bugcrowd, etc.) for reports on the same technology stack, endpoint type, vendor/product, or vulnerability class
- Vulnerability databases (CVE, NVD, Exploit-DB)
- Security advisory mailing lists
- GitHub for proof-of-concept exploits

Document all relevant findings with links and descriptions.

**Extract Attack Patterns**

From each relevant exploit, extract:

- The specific vulnerability condition
- The payloads that worked
- The context/environment where it succeeded
- Any special encoding or obfuscation used
- The patch/fixed version details

Identify common themes and variations.

### Phase 3: Hypothesis Generation

**Check the Payload Library First**

Before committing to a hypothesis, search the shared library at
`projects/payload-library/payload-library.md` (grep/read the file; create it with a header if it does not exist yet):

    grep -i "<vulnerability class> <target endpoint>" projects/payload-library/payload-library.md

If a prior POC matches the class and target:

- **Same class, same endpoint, no mitigation deployed since** → likely
  duplicate. Note the prior POC ID and consider pivoting to a different
  target or a different vulnerability class.
- **Same class, same endpoint, mitigation appears to have been deployed
  since** → the current test may bypass the mitigation. This is a new
  finding, not a duplicate. Read the prior entry for the original payload,
  compare against the current test, and document the bypass.
- **Same class, different endpoint** → not a duplicate. Proceed, but keep
  the prior POC in mind as a related finding.

This is a five-minute check that prevents spending days on work already
done. A library hit is caution, not a verdict — the hypothesis still gets
tested.

**Formulate Test Hypotheses**

Based on source code analysis, historical research, and any library hits,
generate specific hypotheses:

- "If I send [payload] with [encoding], it might trigger [vulnerability] because [reason from code]"
- "The endpoint might be vulnerable to [attack type] due to [missing validation in code]"

Prioritize hypotheses by likelihood and potential impact.

### Phase 4: Exhaustive Testing

**Create Comprehensive Test Matrix**

For each hypothesis, systematically test:

**Payload Types:**

- Standard exploit payloads for the vulnerability class
- Obfuscated payloads (base64, URL, Unicode, etc.)
- Polyglot payloads
- Payloads from historical exploits (Phase 2)
- Payloads from prior POCs in the payload library (Phase 3)

**Mutation Strategies:**

- Case variations (upper, lower, mixed)
- Character substitutions (homoglyphs, similar-looking)
- Whitespace variations (spaces, tabs, newlines, URL-encoded)
- Comment insertion (//, /* */, #, etc.)
- Truncation and partial payloads
- Concatenation with other strings

**Encoding Schemes:**

- URL encoding (single, double, mixed)
- Base64, Base64URL
- Hex encoding
- Unicode (UTF-8, UTF-16, UTF-32)
- HTML entity encoding
- JavaScript string escaping
- JSON escaping
- XML/CDATA escaping
- Custom encoding used by the application

**Context Variations:**

- Different HTTP methods (GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS)
- Different content types (application/json, application/x-www-form-urlencoded, multipart/form-data, text/plain, etc.)
- Different headers (Content-Type, Accept, User-Agent, custom headers)
- Different parameter locations (query string, body, headers, cookies, path parameters)
- Different authentication states (unauthenticated, authenticated with your own test accounts at different privilege levels)

**Execute Tests Methodically**

- Start with the most likely hypotheses
- For each test, document:
  - Exact request (method, URL, headers, body)
  - Response received (status code, headers, body)
  - Any observed anomalies
  - Timestamp
- Send requests with the shell HTTP client of choice (`curl` or equivalent), capturing the full request and response verbatim; for client-side/DOM logic, drive a headless browser from the shell and capture console output/errors
- If a test produces unexpected behavior, investigate further
- If a test triggers an error, analyze the error for clues

### Phase 5: Analysis & Conclusion

**Analyze Results**

- Review all test results systematically
- Look for patterns in responses
- Identify any partial successes or near-misses
- Correlate findings with source code analysis

**Draw Conclusion**

**Vulnerability Confirmed (technically):** If any test successfully exploits the endpoint, run the actor-separation check BEFORE calling it exploitable: does any realistic exploitation path exist where the attacker and victim are different actors — both of which can be self-owned accounts created for the test — and the attacker does not already control the victim's machine, localhost, session, or authored instructions? If not, conclude "boundary analysis required": record the finding as a non-closing chain (apply the bug-classification skill's boundary gate when that skill is in use) instead of proceeding to poc. A technically confirmed injection with no cross-actor path is still a non-closing chain.

Document: steps to reproduce, impact assessment, suggested remediation. Then load **poc** to verify and document — including the mandatory production run.

**Endpoint Proven Secure:** If all tests are exhausted with no vulnerability triggered, document:

- Comprehensive list of all tests performed
- Reasoning for why the endpoint is considered secure
- Any remaining uncertainty or limitations

## Exposed Data — Immediate Handling

If any test or research step surfaces exposed data — customer records, credentials, internal config, PII, session tokens, anything the target was not supposed to serve — preserve it immediately, before doing anything else with the finding.

This is not optional and it is not deferred. The rules:

- **First sight, first write.** The moment the exposure is visible, append it byte-for-byte to the lossless archive at `projects/<name>/.exposed-data.raw` (create it with permissions `0600` if it does not exist). Record: timestamp, source URL, and the data exactly as served. Do not wait for PoC confirmation, boundary analysis, or classification.
- **Never redact the archive.** The archive is byte-for-byte what the target served. Route it through a temp file if needed, but do not scrub anything, even if it looks like a live credential. Sanitized versions belong in the POC, not here.
- **Never test a surfaced credential.** If the archive captures something that looks like a valid credential, do not use it against the target without explicit authorization. Its existence in the archive is the finding; using it is a separate action requiring separate authorization.
- **Cross-reference, don't duplicate.** If a POC is later written for the same exposure, note its POC ID in the archive entry. The archive is the lossless copy; the POC is the redacted-for-secrets documentation meant for submission.

Recording the exposure does not end the scientist workflow. Continue testing, analysis, and conclusion as normal. The archive write happens in parallel with the rest of the work.

## Deliverables

When this skill completes, you should produce:

**Target Profile Document**

- Endpoint details
- Source code location and relevant files
- Internal mechanics summary
- Technology stack

**Research Findings Report**

- List of all relevant historical exploits found
- Extracted attack patterns
- Links to all references

**Test Matrix & Results**

- Complete list of all tests performed
- Request/response pairs for each test
- Any anomalies or notable responses

**Final Assessment**

- Conclusion (vulnerable, secure, or boundary-analysis-required)
- Evidence supporting the conclusion
- Any recommendations or next steps

## Tools & Resources

Use whatever is actually available in the environment; the workflow is tool-agnostic:

- **Code Analysis:** clone repositories with `git clone` and grep/read locally; use the forge's code search (e.g., GitHub) for remote lookups
- **Web Search:** the available web search tools for CVEs, exploits, and bug bounty reports
- **Payload Library:** grep/read `projects/payload-library/payload-library.md` to check prior confirmed POCs before committing to a hypothesis
- **Target Surface:** grep the target's exported surface — OpenAPI specs, GraphQL introspection results, public docs — to locate endpoints or parameters
- **Local Testing:** set up and test against local instances where possible (`git clone` + build + run locally)
- **Live Testing:** shell HTTP client (`curl` or equivalent) for server-side requests; headless browser driven from the shell for client-side DOM logic
- **Exposed Data Handling:** append-first to `projects/<name>/.exposed-data.raw` at first sight of any exposed data — never deferred, never redacted in the archive
- **Proxy Tools:** intercepting proxies for manual manipulation when in a testing environment

## Important Notes

- Always ensure you have proper authorization before testing any endpoint
- Respect rate limits and terms of service
- Do not perform destructive testing on production systems
- Document everything meticulously — this is the scientific method applied to security
- If testing on live systems, use only self-owned test accounts created for the test — never a real customer's account
- Consider the legal and ethical implications of all testing activities
- If the conclusion is "Vulnerability Confirmed," always load **poc** to verify and document; if the conclusion requires boundary analysis, record it as a non-closing chain (or apply the bug-classification skill's boundary gate when available)
- If any exposed data was captured during testing, the `.exposed-data.raw` archive write must have happened before the conclusion was reached — verify this before closing out the phase
- If a prior entry in the payload library matches the current class and target, the hit must be addressed in the assessment (duplicate, mitigation bypass, or related finding) before the phase closes
