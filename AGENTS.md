# Repository agent guidance

Canonical guidance is [CLAUDE.md](./CLAUDE.md); read it before working here.

**Major changes, including major plans and operating rules, require independent Codex and Claude Opus 5.5 reviews of the same pinned comparison before merge readiness.** Only a recorded explicit Don exception can waive a named requirement. Follow the classification, host routing, validation and review procedure in [CLAUDE.md](./CLAUDE.md#required-independent-review).

## Claude review billing

For plans, full reviews, corrections and integration checks from either host,
use a separate official Claude Code CLI process on the designated personal Ultra plan.
Before each run, check `claude auth status --json` privately in the same clean
environment. Verify the owner, Claude.ai login, first-party provider, Ultra
tier and included capacity. A `max` label alone is insufficient.

Never use API keys, environment files, alternate tokens, key helpers, direct
SDKs, hosted actions or paid fallback for reviews. If verification fails or
limits are reached, leave the review pending. Keep credentials and account
details out of prompts and reports. Major changes still require independent
Codex and Claude Opus 5.5 reviews. Verify the returned model.

Use included usage only. Verify that paid overages are disabled before reviewing.
