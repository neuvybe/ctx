# Repository agent guidance

Canonical guidance is [CLAUDE.md](./CLAUDE.md); read it before working here.

**Major changes, including major plans and operating rules, require independent Codex and Claude Opus 5.5 reviews of the same pinned comparison before merge readiness.** Only a recorded explicit Don exception can waive a named requirement. Follow the classification, host routing, validation and review procedure in [CLAUDE.md](./CLAUDE.md#required-independent-review).

## Claude review billing

For every Claude review, run the official Claude Code CLI directly in a
separate process on the designated personal Ultra plan. Skip the shared Python
launcher. This December 17, 2026 instruction supersedes older Claude
review methods only. All other review requirements still apply.

Before each run, privately check `claude auth status --json` in the same
clean environment. Verify the owner, Claude.ai login, first-party provider
and Ultra tier. A `max` label alone is insufficient. Separately check
[Claude usage](https://claude.ai/settings/usage) for included capacity
and confirm that paid usage credits are disabled.

Never use API keys, environment files, alternate tokens, key helpers, direct
SDKs, hosted actions or paid fallback for reviews. Keep credentials and
account details out of prompts and reports. If a check fails or capacity
is uncertain, leave the review pending. Verify the returned model.

Major changes still require independent Codex and Claude Opus 5.5 reviews
of the same pinned base and head. Follow the internal review procedure.
