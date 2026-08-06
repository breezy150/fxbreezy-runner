# FxBreezy Runner

Public GitHub Actions scheduler for the private FxBreezy analyst repository.

- Weekday FX scans: minutes 7, 22, 37, and 52 of every hour
- Weekend crypto scans: minutes 7 and 37
- Sunday weekend-gap report: 22:30 UTC
- One scan at a time through workflow concurrency
- Read-only Telegram health validation before analysis
- Three state-push attempts, with visible workflow failure if persistence fails

The extra weekday checks are intentional. GitHub schedules are best-effort,
while the strategy only permits signals from a 30-minute candle for 45 minutes
after it closes.
