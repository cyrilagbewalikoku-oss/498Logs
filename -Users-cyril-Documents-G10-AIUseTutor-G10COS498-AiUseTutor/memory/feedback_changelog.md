---
name: Keep CHANGELOG.md updated on every agent-code edit
description: Before ending any turn in which you edited agent code, append a plain-English dated entry to the local CHANGELOG.md
type: feedback
originSessionId: 7ca23967-f9c1-42d9-8b59-eb0749c9118a
---
Whenever you edit a file within the SAGE agent scope during a session, append a dated plain-English entry to `CHANGELOG.md` at the repo root **before ending the turn**.

**Agent scope (files that trigger an entry):**
- `sage/**`
- `.claude/skills/**`
- `CLAUDE.md`
- `scripts/**`

Files outside this scope (e.g. `data/users/*.json`, `docs/**`, `.gitignore`, `.githooks/**`) do not require a CHANGELOG entry unless Cyril asks.

**Entry format:**
```
- **[<relative/path>]** <what changed in plain English>. <Why / downstream effect in one sentence>.
```

**Placement:**
- `CHANGELOG.md` has an HTML marker `<!-- CHANGELOG-INSERT-BELOW -->` near the top. New entries go directly under that marker.
- Group under today's date with the header `## YYYY-MM-DD` and a subsection `### Local edits`.
- If today's date header already exists, append to its `### Local edits` subsection. If it doesn't, create a fresh block.
- Newest date on top — always insert immediately after the marker.

**Example turn output (shape only):**
```
## 2026-04-21

### Local edits
- **[.claude/skills/prompt-coaching/SKILL.md]** Tightened the ACK+NUDGE merging rule so SAGE doesn't lecture before the learner predicts. Why: feedback felt too scripted in testing.
```

**Why:** Cyril wants a personal, local-only log of agent changes so teammates who pull the branch (and future-Cyril) can see what changed and why in plain English, without having to read diffs. The file is gitignored — it never leaves his machine. The companion `.githooks/post-merge` hook logs commits pulled from teammates; Claude is responsible for logging edits made during sessions.

**How to apply:**
- Trigger: you used Edit/Write/MultiEdit on any file matching the agent scope above during this turn.
- Check if `CHANGELOG.md` exists (`ls` at repo root). If it's been deleted, skip silently — don't recreate.
- Write the entry as one of the final actions of the turn, before the closing user-facing summary.
- Keep each entry to one line. The path tag + one or two sentences is enough. No multi-paragraph explanations.
- Do not add CHANGELOG entries for changes to CHANGELOG.md itself, `.gitignore`, or `.githooks/` — those are meta.
- Do not add entries retroactively for commits not made in the current session — the `post-merge` hook covers historical/pulled commits.
