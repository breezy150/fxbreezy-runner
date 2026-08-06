# FxBreezy Runner

Manual GitHub Actions fallback for the private FxBreezy analyst repository.

- One scan at a time through workflow concurrency
- Read-only Telegram health validation before analysis
- Three state-push attempts, with visible workflow failure if persistence fails
- Manual scan or weekend-gap mode with an optional dry run and symbol subset

Automatic cron is intentionally disabled because observed GitHub schedule
events were delayed or skipped beyond the strategy's 45-minute freshness
window. The Windows `FxBreezyScan` task is the primary 15-minute scheduler;
this workflow remains available for manual recovery and diagnostics.
Manual runs default to dry-run mode; live Telegram sending must be selected
explicitly.
