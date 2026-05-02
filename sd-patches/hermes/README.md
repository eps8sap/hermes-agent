# SD Hermes Slack context patch artifacts

This branch preserves SD/HSD-specific local Hermes Slack gateway changes that existed on the Sapid Design VPS before the May 2026 Hermes update.

The live local branch on the VPS is `sd-slack-context-preserve-2026-05-02` at commit `d70024809` based on Hermes commit `648b89911`.

Why this artifact branch exists:
- The active GitHub OAuth token currently lacks `workflow` scope.
- Pushing the old-base branch directly was blocked because its history would create/update upstream workflow files.
- This branch is based on the fork's current `main` and stores the exact patch as an artifact without modifying workflow files.

Patch contents:
- `sd-slack-context-preserve-2026-05-02.patch` — exact `git show --binary` patch for the preserved commit.
- `sd-slack-context-preserve-2026-05-02.commit.txt` — commit metadata/stat.

SD behavior preserved by the patch:
- `SLACK_REQUIRE_MENTION_EVERY_MESSAGE`
- `SLACK_CHANNEL_CONTEXT_ENABLED` / channel context limit
- Slack thread context keeps other bots' messages while excluding only HSD's own bot messages
