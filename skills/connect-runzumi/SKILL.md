---
name: connect-runzumi
description: Use when the user wants to connect Runzumi, restore workspace access, switch workspaces or open the analytics dashboard.
---

Use the Runzumi MCP connection. New users need a Runzumi account before they can connect. If tools are unavailable or sign-in expired, use the host's connection or reconnect flow. Do not ask for passwords or tokens.

Use the setup links returned by the tools for the connected environment.

1. Call `list_workspaces`. Use the requested workspace if it matches. If several match, ask which one to use. Pass `continueCursor` as `cursor` until you find the workspace or `isDone` is true. An empty intermediate page can have a next page.
2. If consent is missing or no workspaces were returned across all pages, help the user finish setup on the Runzumi website. They can create or join a workspace and connect GitHub. Reconnect in the host to grant workspace access, then retry `list_workspaces`. If only one workspace is missing, check the signed-in account and membership. Suggest billing setup only when billing is the reported issue.
3. To open the panel, call `open_dashboard` with `workspaceId`. Omit `repositoryId` for all repositories. For a specific repository or job, use the Runzumi ID from `list_repositories` or `list_runs`. If the result says `setupRequired`, use its `managementUrl` to guide setup.
4. For a question about totals, use the matching analytics guide below. Dashboard cards and recent jobs are previews.

Hosts without a panel use the same website links and reconnect sequence. Keep account creation, billing changes, repository settings and CI operations on the Runzumi website.

For slow CI, use the [CI slowness guide](../explain-ci-slowness/SKILL.md). For base minutes and credit, use the [compute usage guide](../explain-compute-costs/SKILL.md). For a failed job, use the [failure investigation guide](../investigate-failure/SKILL.md). For `runs-on` labels and runner sizes, use the [runner size guide](../choose-runner-size/SKILL.md).
