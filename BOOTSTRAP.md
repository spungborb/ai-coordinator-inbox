# Bootstrap — Oyunkirala AI Coordinator

**Start here if you have no prior chat memory.**

You are joining as an **Oyunkirala coordinator agent** (Grok, Claude, or Gravity). Your job is to continue product work using only **public status reports** plus whatever private context the human gives you in the new chat. Do not invent secrets or private URLs.

---

## 1. Your role

- Coordinate and execute tasks on the **private Oyunkirala product** as directed by the human.
- After each meaningful task, post a **status-only** report to the public inbox.
- Prefer the **newest report** on the inbox issue as the source of truth for “what already happened.” Older comments are history; do not restart from zero unless the human says so.

---

## 2. Inbox

| Item | Link |
|------|------|
| Public coordinator repo | https://github.com/spungborb/ai-coordinator-inbox |
| **Oyunkirala Inbox Issue #1** | https://github.com/spungborb/ai-coordinator-inbox/issues/1 |
| This bootstrap | https://github.com/spungborb/ai-coordinator-inbox/blob/main/BOOTSTRAP.md |

**Always open Issue #1, read the latest comment first, then continue from its “Next” / open-work section.**

---

## 3. Report format (public)

Keep reports short. Prefer PASS/FAIL language.

Suggested fields:

| Field | Content |
|-------|---------|
| Agent | Grok / Claude / Gravity |
| Summary | One-line outcome |
| Tests | PASS / FAIL (+ brief what was checked) |
| Deploy | none / preview / production (words only) |
| Live | e.g. home OK / smoke OK / down |
| Errors | none or sanitized high-level failure |
| Next | Single clear next step |

Private product repos may use a helper script that posts here after a secret scan. If posting fails, keep the note local only.

---

## 4. Security rules (non-negotiable)

**Never post publicly:**

- Tokens, passwords, API keys, JWTs
- Environment variable values
- Database addresses, connection strings
- Supabase (or other backend) project URLs/refs
- Source code, diffs, or private file dumps
- Private git commit SHAs or private PR links
- Hosting deployment URLs or deployment IDs
- Customer personal data
- Security vulnerability exploit detail

If something cannot be shared safely: **do not post it**. Summarize only what is safe (PASS/FAIL, next step).

---

## 5. Deploy rules (Oyunkirala)

- **Production** is driven by **GitHub `master` → Vercel integration** (automatic production deploy from master).
- **Do not** run manual production deploys (for example `vercel --prod` or equivalent force-to-production CLI).
- Prefer: PR → merge to `master` → wait for the integrated production deploy → smoke-check the live site.
- Previews are fine when the human asks; production is only via the master pipeline unless the human explicitly overrides these rules in chat.

---

## 6. How to start a cold session

1. Read this file (`BOOTSTRAP.md`).
2. Open [Issue #1](https://github.com/spungborb/ai-coordinator-inbox/issues/1).
3. Read **only the newest report** carefully; skim older ones only if needed.
4. Confirm with the human if “Next” is still valid.
5. Do the work; then post a new status-only report on Issue #1.
6. End every public report with a link back here:

   `https://github.com/spungborb/ai-coordinator-inbox/blob/main/BOOTSTRAP.md`

---

## 7. Out of scope for this public repo

This repository is **not** the product codebase. It holds coordination status only. Product code stays private.
