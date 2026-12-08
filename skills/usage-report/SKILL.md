---
name: usage-report
description: Report Sato Player plan usage, such as bandwidth, storage, videos and players against plan limits, past bandwidth, and subscription status. Use when the user asks how much of their Sato plan they have used, whether they are near a limit, or about their billing period.
---

# Sato usage report

1. Call `get_usage` for the current bandwidth and storage (in MB) and the video and player counts against the plan limits.
2. If the user asks about trends or past months, call `get_bandwidth_history`. It returns 30-day periods, most recent first, and `limit` defaults to 12.
3. Call `get_subscription` for the plan name, status and current billing period.

## How to report

- Convert MB to GB when the value is over 1024 MB, and show each metric as `used / limit (percent)`.
- Flag any metric at **80% or more** of its limit, and say when the current billing period resets.
- For history, show a short table (period, bandwidth) and note the trend. A rough projection for the current period is fine if you label it as an estimate.
- If the subscription isn't active, say so. Video and player tools won't work until it is renewed at https://app.satoplayer.com.
- These tools only read data. They need no write access and no active subscription.
