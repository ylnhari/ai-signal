# AI Signal project instructions

**Agent work split:** Antigravity first, then Codex; spend Claude tokens only when all of those are out. When Antigravity runs out of quota on one Google account, Claude switches Antigravity to the next subscribed account itself and carries on without waiting: sign Antigravity out, start its Google sign-in, complete it in the browser profile already signed in to that account, approve, and continue the work. Move to Codex only after every subscribed Antigravity account is out. Antigravity and Codex build; Claude orchestrates and reviews. Any Claude session starts on Sonnet and moves to Opus only when the task needs it.

This repository contains only the public static site. The editorial pipeline, research inputs, credentials, and source datasets remain private and must not be added here.

- Preserve existing editions and source links unless the task explicitly changes them.
- Treat content updates as publication changes: verify dates, internal navigation, source attribution, and external links before committing.
- Do not invent or alter editorial claims without an approved source record.
- Never add private pipeline files, personal data, tokens, `.env` files, or unpublished drafts.
- Do not commit, push, deploy, or publish unless explicitly requested.

## Living artifacts

**Re-check weekly; refresh on drift.**

Daily editions under `days/` are dated snapshots — never rewrite them. These
pages instead claim to describe *the present*, so they need re-checking:

| Artifact | What goes stale | Upstream source |
|---|---|---|
| `index.html` sidebar, benchmark links | Links and names of external artifacts (titles drift when the target is renamed), plus edition counts and "Latest" / "Since" dates. | The linked pages themselves. |

Refresh rules:
- The benchmark pages moved to the learning portal (`ylnhari/learn`, `tools/model-bench/`); the `bench*.html` files here are redirects only.
- If `index.html` is produced by an external generator rather than hand-edited,
  fix the generator too; otherwise the next publish silently reverts the edit.
- Verify every external link still resolves and still carries the name used here.
