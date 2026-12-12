---
name: explain-compute-costs
description: Use when the user asks about Runzumi base minutes, job costs, usage trends, remaining credit, cache charges, or forecasts.
---

Lead with **base minutes**. One base minute is 120 billed vCPU-seconds. A four-vCPU runner billed for ten minutes uses 20 base minutes. Elapsed time, compute usage, credit debits, and payments answer different questions.

Use `list_workspaces` to select the workspace. Resolve ambiguous names before reading data. If access expires, use the host's reconnect flow. Never ask for passwords or tokens.

## Workspace or repository usage

For the `billing` role, call `get_dashboard` only. Use `data.snapshot.usage` for workspace totals when `usageScope` is `workspace` and `usageCompleteness` is `complete`. Otherwise report that complete usage is unavailable. This role cannot read individual repositories or jobs.

For other roles, call `get_usage` once with just `workspaceId` for the whole authorized workspace. Dashboard cards and recent jobs are previews. Do not sum them or loop over repositories to reconstruct workspace totals. If the aggregate fails, report the gap.

For a named repository, find its Runzumi ID with `list_repositories`. Follow the cursor even on empty pages until you find the repository or `isDone` is true. Supply `repositoryId` to narrow the usage call.

- The window covers 30 UTC days including today. There is no date filter. Use the requested dates within that window and disclose any missing coverage. Label today as partial.
- Sum `vcpuSeconds` across the selected dates, then divide by 120. Round only for display. Report the scope, dates, jobs, and base minutes. Preserve zero values. Never infer usage outside the window.
- Rows represent days with jobs or settlements. A job can settle on a different day. A day with minutes and zero new jobs is possible. Daily rows do not identify jobs or credit sources.
- For comparisons, use equal periods of complete days. By default compare the last seven full UTC days with the previous seven. Give absolute changes. Omit percentages when the baseline is zero.
- For a forecast, divide settled base minutes by the number of complete calendar days in the covered period, including inactive days. State the dates, daily rate, projection end date, and constant-usage assumption. Never present a forecast as a charge.

## One job or workflow

Find the attempt with `list_runs` using `start` and `end` in epoch milliseconds. Match the GitHub run, job, and attempt. Call `get_run` with the Runzumi `id` as `jobId`. Count each attempt once. Logs are unnecessary for usage.

Use `data.job.billedVcpuSeconds` divided by 120. For example, 4,800 billed vCPU-seconds equal 40 base minutes. If the quantity is missing, report it as unavailable. Mark unsettled quantities as provisional. Report write-offs and estimates when indicated by `billingResolution`.

Use the recorded quantity even for historical jobs. The job's `priceVersion` determines its runner weight. When it is absent, the rate schedule is unknown. Execution time alone can miss VM startup, cleanup, or a billing minimum. For runner changes, compare base minutes on equivalent work using the [runner size guide](../choose-runner-size/SKILL.md).

`get_run_statistics` reports timing and success rates. Neither `costUnits` nor `costCount` gives a minute total. If `compatibility.diagnosticsAvailable` is false, disclose missing details that affect the answer.

## Credit and extra cache

For credit questions, go directly to `get_dashboard` after selecting the workspace. Read `data.snapshot.billing` only if the role permits it. If billing is null or a field is absent, explain the limitation.

- Divide `balanceVcpuSeconds`, `reservedVcpuSeconds`, and `includedVcpuSeconds` by 120. Keep the signed balance, reserved credit, and included allowance separate. Do not add the allowance to the balance.
- Divide `cacheStorageVcpuSeconds` by 120 for extra cache charges this billing period. Report `cacheStoragePaidGiB` as paid extra capacity. Keep cache separate from job usage.
- Use `periodStart` and exclusive `periodEnd` for the billing period. Both use epoch milliseconds. The 30-day usage window can span two periods.
- BYOC compute usage can exceed credit consumed. Runzumi applies its BYOC adjustment once per execution. Never apply it again to ledger balances. Daily totals can mix tariffs.
- Estimate days of credit left only with a positive, representative credit consumption rate and a known balance on the same basis. State assumptions about renewals, top-ups, cache, and pending holds. If debits cannot be established, report the usage trend instead.

## Payments and dollar questions

`costUnits` records tariff value. It does not show what the customer paid. Never convert it, limits, or base minutes into dollars paid. Plans, included minutes, top-ups, bonus minutes, discounts, refunds, and fees can all change the effective price.

For actual payments, direct an authorized user to Billing for the selected workspace. Use the returned `appUrl` with `/billing?workspace=<encoded workspaceId>`. Check successful transactions and receipts separately from pending or failed attempts. These tools do not expose a complete transaction history or the paid value of credits consumed by each job. Say so if asked for an exact dollar amount. Keep any external provider invoice separate.
