# Cross-Project BI Insights (`bi-insights`)

A Jira eazyBI-style **Cross-Project Efficiency & Workload BI Cockpit** plugin for DooTask v2, built with a **100% MoonBit 1.0 Native single-binary backend**, **SQLite WAL**, and **React 19 + Tailwind v4 + Radix UI** SPA frontend.

## Core Capabilities

- **Zero Manual Entry, Real DooTask Data**: Incremental sync engine pulls real projects (`api/project/lists`) and tasks (`api/project/task/lists`) via user app token or background `dts_` service token into local SQLite (`projects_cache`, `tasks_cache`, `daily_snapshots`, `sync_runs`). Respects strict per-user project permissions—no fake/mock projects.
- **Portfolio Overview & Traffic-Light Health Board**: Executive KPIs (Active Projects, In-Progress Tasks, On-Time Delivery Rate, Overdue Tasks, Stale Risks) and automatic Green / Yellow / Red project health grading.
- **Delivery Trend & Cycle Analytics**: Switch between Last 7d / 14d / 30d or Custom date range to inspect daily Created vs Completed bars, Remaining burndown line, On-Time Delivery Rate, average cycle days, and Priority Breakdown.
- **Member Cross-Project Workload Heatmap**: Aggregates active, overdue, high-priority, and 7-day completed tasks across all projects with real circular avatars (`fetchUsers`). Automatically highlights members exceeding `BI_OVERLOAD_THRESHOLD` and supports click-to-inspect open tasks.
- **Overdue & Stale Risk Drill-Down**: Surfaces all overdue and idle (> `BI_STALE_DAYS`) tasks; click any task to open DooTask's native task detail dialog (`openTask`), or send a one-click nudge message to assignees.
- **Saved Custom Report Views, Weekly Group Digests & 3-Sheet Excel Export**: Bookmark filter presets, schedule weekly Markdown reports to DooTask group chats (with instant test send), and export a 3-worksheet `.xlsx` report via a 60s one-time download link.

## Architecture & Performance

- **Single Native Binary**: MoonBit 1.0 Native compiled & stripped on `gcr.io/distroless/cc-debian12` (<= 35 MB).
- **4-Layer Cold Start Optimization**: Pre-compressed `.br` (q11) + `.gz` (L9) static serving (`serve_static_with_headers`), lazy-loaded `xlsx`/secondary views/drawers, 0ms theme-adaptive inline skeleton, and single-flight app token + parallel bootstrap requests.
