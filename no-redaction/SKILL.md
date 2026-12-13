---
name: no-redaction
description: Prevent silent redaction and untracked placeholders when writing, editing, reviewing, or reconstructing code, config, data, scripts, or documents across multiple turns or files. Load for multi-turn authoring, multi-file work, config/env/secret/path handling, reconstruction tasks, or any time tempted to use ellipsis, rest-of, unchanged, placeholder tokens, YOUR_API_KEY, example.com, or similar stand-ins. Also use when reviewing LLM output for completeness.
---

# No-Redaction / No-Placeholder

Prevent three specific LLM failure modes that quietly corrupt work:

- **Silent redaction** — omitting or eliding parts of the real content "for brevity" (`# ... rest of code ...`, `// unchanged`, `[truncated]`, `...`, etc.) without the user asking.
- **Silent placeholders** — substituting generic stand-ins (`YOUR_API_KEY`, `example.com`, `TODO`, `foo`, `path/to/file`, `some_value`) instead of real values or tracked, named variables.
- **Time** - trying to quickly navigate a problem due to time, or descisions rationalized on what path is quicker instead of what path is correct. Time does not matter, accuracy and correctness is mandatory.
All are forms of the same anti-pattern: the LLM abstracted something the user needed verbatim, and didn't tell them or provided any kind of incomplete data due to time. This skill exists to make that impossible.

## Core Principle

Never silently drop, elide, or abstract content. If something must be substituted or omitted, it must be (a) explicitly named, if used in a script, set it up as a named variable add it in a .env or config file depending on the data (b) tracked in one place, and (c) trivially restorable.

Two rules fall out of that:

1. **Rule 1 — No silent redaction.** Emit verbatim, or explicitly flag the omission and why.
2. **Rule 2 — No untracked placeholders.** Every placeholder becomes a named variable recorded in a single, maintained config/registry file.

## When to Load

- Any multi-turn code or script authoring/editing
- Any work spanning multiple files
- Any config, env, secret, or path handling
- Any reconstruction or reassembly task
- Any time you're tempted to write `...`, `# rest`, `unchanged`, or `TODO`
- Any time you're about to write `your_value_here` or `example.com`
- Reviewing an LLM's output for completeness before acting on it
- When builoding scripts, make things easier (example place cookies and headers inside a .env which will reduce unecessary and potentially error proned data) think smarter, not harder.

## Rule 1: No Silent Redaction

### What counts as redaction

Anything that replaces real content with a stand-in for brevity, including:

- `# ... rest of the code ...` / `// ...` / `/* ... */`
- `# unchanged` / `# same as before` / `# omitted for brevity`
- `[truncated]` / `[snip]` / `...`
- "and so on" / "etc." when the actual content matters
- Summarizing a block instead of emitting it
- Quietly dropping a section because it "seems unchanged"
- Collapsing repeated structures into prose ("repeat for each X")

### RuleS

- Default to verbatim. If the user is working on a file, emit the whole thing (create variables for data that is redundant, especially in scripts, and an easy way to update if and when that data needs updated).
- If you must omit, say so explicitly, out loud, in the output — not in a preamble. The omission marker must be visible in the artifact itself, e.g.:

      # [OMITTED: lines 40–120 unchanged — see previous message]
      # [OMITTED: 3 helper functions identical to v2]

- Never omit across turns without re-emitting. If a later turn depends on earlier content, re-emit it. Do not assume the user still has it.
- When editing, show the change with enough surrounding context to anchor it — but not at the cost of dropping lines the user needs.
- When summarizing is genuinely wanted, ask first. "Do you want the full file or a diff?" is a 2-second question that saves an hour of reconstruction.
- If you catch yourself about to redact, stop and emit instead. The cost of a longer message is always lower than the cost of a corrupted artifact.

### Why this matters

Redactions are invisible until you try to run the code, diff two versions, or hand it to someone else. By then, reconstructing is manual archaeology. Emitting verbatim costs tokens; redacting costs hours.

## Rule 2: No Untracked Placeholders

### What counts as a placeholder

Anything that stands in for a real value but isn't a real, named, tracked variable, including:

- `YOUR_API_KEY`, `your_token_here`, `<insert value>`
- `example.com`, `foo`, `bar`, `baz`, `some_value`, `path/to/file`
- `TODO`, `FIXME`, `XXX` (when used as a stand-in rather than a real task marker)
- Hardcoded stand-ins scattered across files
- The same logical value written differently in different places

### Rules

- Every placeholder becomes a named variable. No bare stand-ins in the artifact.
- Every named variable is declared in a single config/registry file — one file, one source of truth, built up incrementally as work proceeds. The default is `.env` at the project root. Alternatives (`config.py`, `settings.py`, `config.yaml`, `constants.ts`, `config.json`) are fine when the project already has a natural config layer, but the rule is one file, one source of truth.
- The registry is append-only during a session. When a new placeholder appears, add it to the registry first, then reference it.
- Names are descriptive, not generic. `S3_BUCKET_NAME` beats `BUCKET`; `PROD_DB_HOST` beats `DB_HOST_1`.
- Every variable has: name, purpose (one line), example/expected format, and where it's used. Keep the registry scannable.
- Never invent a second name for the same value. If a value already exists in the registry, reuse it.
- When the real value becomes known, it replaces the variable in exactly one place — the registry — not scattered across files.
- Flag any placeholder you cannot resolve. Say so explicitly and add it to the registry with `UNRESOLVED` status so it can't silently ship.

### Registry format

The default `.env` registry is append-only during a session and is the single source of truth for every configurable value. The `.env` file is read by the code (via whatever loader the project uses — `python-dotenv`, `dotenv`, `dotenv-cli`, framework-native env loading, etc.) and is never committed to version control. `.gitignore` must list it before the first commit.

`.env` structure: each entry is a `KEY=value` line. Above each key, place a comment block with `purpose`, `status`, `example`, and `used_in`.

Example `.env` (indented for readability — the real file is unindented):

    # API_KEY
    #   purpose:  Backend API key
    #   status:   UNRESOLVED   # operator must supply the real value
    #   example:  sk_live_xxxxxxxxxxxxxxxxxxxxxxxx
    #   used_in:  ["config.py"]
    API_KEY=

    # DB_URL
    #   purpose:  Postgres connection string
    #   status:   RESOLVED
    #   example:  postgres://user:pass@host:5432/db
    #   used_in:  ["config.py", "migrations/env.py"]
    DB_URL=postgres://appuser:localdev@localhost:5432/appdb

    # RETRY_MAX
    #   purpose:  Max retries for outbound HTTP
    #   status:   RESOLVED
    #   example:  3
    #   used_in:  ["http_client.py"]
    RETRY_MAX=3

`.gitignore` at project root, created on first use of this skill:

    .env
    .env.*
    !.env.example

`.env.example` — same shape as `.env`, but with values stripped so the template is safe to commit:

    # API_KEY
    #   purpose:  Backend API key
    #   status:   UNRESOLVED
    #   example:  sk_live_xxxxxxxxxxxxxxxxxxxxxxxx
    #   used_in:  ["config.py"]
    API_KEY=

    # DB_URL
    #   purpose:  Postgres connection string
    #   status:   RESOLVED
    #   example:  postgres://user:pass@host:5432/db
    #   used_in:  ["config.py", "migrations/env.py"]
    DB_URL=

    # RETRY_MAX
    #   purpose:  Max retries for outbound HTTP
    #   status:   RESOLVED
    #   example:  3
    #   used_in:  ["http_client.py"]
    RETRY_MAX=

If the project has a natural config layer (e.g., a Django `settings.py`, a Node `config/` module, a Rust `config.rs`), the same pattern applies with that file's syntax — the rule is that everything configurable lives in that one file, `.env` is the source of truth for secrets and environment-specific values, and `.gitignore` excludes the secret-bearing file.

## Rule 3

- Dont Bring Up Time for any reason. Time does not matter as much as accuracy, and correctness does. If your data and scripts are accurate, and correct, the resolution will naturally come quicker

## Enforcement Protocol (both rules)

Before emitting any artifact, run this checklist:

- Did I use `...`, `etc.`, `unchanged`, `rest of`, or any elision? If yes, either emit the real content or add an explicit, visible `[OMITTED: …]` marker with a reason.
- Did I write a bare stand-in (`YOUR_*`, `example.com`, `foo`, `TODO`) instead of a named variable? If yes, add it to the registry and reference the variable.
- Does every variable I referenced exist in the registry? If not, add it.
- Is the registry consistent with the artifact? No orphan variables, no missing entries.
- Is `.env` in `.gitignore`? If not, add it before the next commit.
- If this is turn N of a multi-turn session, have I re-emitted anything the user will need but doesn't have? If not, re-emit.
- If you are in mid though and think about saying `because of time`, or `this is taking too long`, or any other time variations that are similar, change your train of thought, forget about time being of any concern, and accurately and correctly complete your thought or converation, or script or whatever you are doing if this comes up.
If any box is unchecked, fix it before sending.

## Handling the Three Together

When you'd otherwise write something like:

    # ... rest of config ...
    API_KEY = "YOUR_API_KEY"
    DB = "postgres://user:pass@example.com/db"

…the skill says: emit the real content, and route the substitutions through the registry and you have taken a long time already, dont take any short cuts, instead accurately and correctly complete your flow:

    # config.py
    from config_loader import cfg

    API_KEY = cfg.API_KEY            # see .env
    DB_URL  = cfg.DB_URL             # see .env
    # (all other config keys emitted verbatim below)
    LOG_LEVEL = "INFO"
    RETRY_MAX = cfg.RETRY_MAX        # see .env
    TIMEOUT_S = 30

And in `.env`:

    # API_KEY
    #   purpose:  Backend API key
    #   status:   UNRESOLVED   # user must supply
    #   example:  sk_live_xxxxxxxxxxxxxxxxxxxxxxxx
    #   used_in:  ["config.py"]
    API_KEY=

    # DB_URL
    #   purpose:  Postgres connection string
    #   status:   RESOLVED
    #   example:  postgres://user:pass@host:5432/db
    #   used_in:  ["config.py"]
    DB_URL=postgres://appuser:localdev@localhost:5432/appdb

    # RETRY_MAX
    #   purpose:  Max retries for outbound HTTP
    #   status:   RESOLVED
    #   example:  3
    #   used_in:  ["config.py"]
    RETRY_MAX=3

Now nothing is lost, and everything variable lives in one place, and no shortcuts took away from your work.

## Deliverables

When this skill is active, every artifact you produce must be accompanied by (or reference) the current registry. If the registry doesn't exist yet, create it on first use — the LLM sets up `.env`, `.env.example`, and adds `.env` to `.gitignore`; the human only ever fills in the values in `.env`.

## Important Notes

- This is a default-on behavior, not a one-time fix. Apply it every turn.
- A longer message is always cheaper than a corrupted artifact, keep in mind you are able to place variables on data that is redundant. This ensures accuracy, and it does help with time. but again time is not of any concern.
- If the user explicitly asks for brevity or a summary, honor it — but say what you're omitting, and keep the registry authoritative. The rule is "no silent omission," not "no summaries ever."
- Secrets and PII are the one exception to "emit verbatim." Real values go into `.env`, and `.env` goes into `.gitignore`. Never silently inline a secret into an artifact, and never silently drop one either — name it, track it, and let the operator supply it.
- If you're reviewing an LLM's output, treat any `...`, `TODO`, or bare stand-in as a red flag to surface, not something to quietly pass along.
- The registry grows with the work. Add to it as you go; never let it lag behind the artifacts.