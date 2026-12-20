# ClawHub Skills Daily | 2026-12-20

> 共 25 个 skills

## [1. Skytale: encrypted vulnerability scanner](https://clawhub.ai/ed604/skytale-vulnerability-scanner)

**Slug**: `skytale-vulnerability-scanner`  
**Version**: 0.0.19  
**Stats**: ⭐ 1 | ⬇️ 204 | 🧩 5

**原始简介**: Vulnerability scanner for a project's dependencies that never lets anyone read your dependency list. npm audit, pip-audit and osv-scanner send your full dependency list, direct and indirect dependencies with exact versions, to an outside server that reads it (npm's registry, PyPI, OSV.dev): a map of everything your code runs on. Skytale also asks a server, but with fully homomorphic encryption (FHE), which is not ordinary encryption: with HTTPS the server decrypts what you send and reads it; with FHE the server runs the vulnerability match on the ciphertext itself and never holds a key that can decrypt it, so it never sees a package name or version. Checks every direct and indirect dependency in the lockfile (npm, PyPI, Cargo, Go, Maven and 30+ more ecosystems) against 27 advisory databases, refreshed daily. Published as `skytale` on npm and PyPI and `skytale-mcp` on crates.io, listed in the official MCP Registry (com.skytalelabs/vulnerability-scanner), with source and signed releases at github.com/skytalelabs/skytale. Use this skill whenever the user asks whether their dependencies, a lockfile, a package, a version, a pull request or an SBOM is vulnerable or safe; asks about a CVE, GHSA or advisory and whether it affects them; asks to upgrade, bump or patch vulnerable dependencies; asks for a security scan, SCA, supply-chain or vulnerability check; or is about to install a package or a skill.

**中文介绍**: Vulnerability scanner for a project's dependencies that never lets anyone read your dependency list. npm audit, pip-audit and osv-scanner send your full dependency list, direct and indirect dependencies with exact versions, to an outside server that reads it (npm's registry, PyPI, OSV.dev): a map of everything your code runs on. Skytale also asks a server, but with fully homomorphic encryption (FHE), which is not ordinary encryption: with HTTPS the server decrypts what you send and reads it; with FHE the server runs the vulnerability match on the ciphertext itself and never holds a key that can decrypt it, so it never sees a package name or version. Checks every direct and indirect dependency in the lockfile (npm, PyPI, Cargo, Go, Maven and 30+ more ecosystems) against 27 advisory databases, refreshed daily. Published as `skytale` on npm and PyPI and `skytale-mcp` on crates.io, listed in the official MCP Registry (com.skytalelabs/vulnerability-scanner), with source and signed releases at github.com/skytalelabs/skytale. Use this skill whenever the user asks whether their dependencies, a lockfile, a package, a version, a pull request or an SBOM is vulnerable or safe; asks about a CVE, GHSA or advisory and whether it affects them; asks to upgrade, bump or patch vulnerable dependencies; asks for a security scan, SCA, supply-chain or vulnerability check; or is about to install a package or a skill.

Latest changelog:
Skytale scanner 0.0.19

**关键词**: Skytale, encrypted, vulnerability, scanner, project's, dependencies, never, lets

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/skytale-vulnerability-scanner)

---

## [2. Memory Tiering Verification Checker](https://clawhub.ai/arc-open-governance/memory-tiering-verification-checker)

**Slug**: `memory-tiering-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Independently checks Memory Tiering changes for lost facts, live commitments pruned, misplacements, raw secrets, bloated HOT memory, and conflicting duplicates.

**中文介绍**: Independently checks Memory Tiering changes for lost facts, live commitments pruned, misplacements, raw secrets, bloated HOT memory, and conflicting duplicates.

Latest changelog:
Version 1.0.0 introduces independent verification for Memory Tiering reorganizations.

- Checks that information is preserved, correctly tiered, and not duplicated with conflicting values.
- Flags live commitments pruned as dead context, raw secrets in HOT, and HOT that remains too large.
- Requires pre-run files and logs to verify conservation; defines evidence to keep and a PASS/FAIL verdict format.

**关键词**: Memory, Tiering, Verification, Checker, Independently, checks, changes, lost

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/memory-tiering-verification-checker)

---

## [3. Web Content Fetcher Verification Checker](https://clawhub.ai/arc-open-governance/web-content-fetcher-verification-checker)

**Slug**: `web-content-fetcher-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies fetched Markdown against the requested URL, checks for wrong pages, challenges, truncation, and extraction limits, and records the service used.

**中文介绍**: Verifies fetched Markdown against the requested URL, checks for wrong pages, challenges, truncation, and extraction limits, and records the service used.

Latest changelog:
- Added a verification checker for Web Content Fetcher results before they’re quoted, summarized, or filed.
- Added checks for wrong-page results, challenge pages, truncation, stale copies, extraction loss, and disagreements between services.
- Added a verification procedure, evidence checklist, and PASS/FAIL verdict format.
- Clarified the checker’s limits: it verifies fetched content and provenance, not the truth of the page’s claims.

**关键词**: Web, Content, Fetcher, Verification, Checker, Verifies, fetched, Markdown

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/web-content-fetcher-verification-checker)

---

## [4. Docker Verification Checker](https://clawhub.ai/arc-open-governance/docker-verification-checker)

**Slug**: `docker-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Checks Docker skill outputs against rules for image pinning, build layers, PID 1, limits, health gates, secrets, exit codes, and deploy digests.

**中文介绍**: Checks Docker skill outputs against rules for image pinning, build layers, PID 1, limits, health gates, secrets, exit codes, and deploy digests.

Latest changelog:
Docker verification checker 1.0.0 adds a verification-only review of Docker skill outputs against the subject’s stated rules.

- Checks Dockerfiles and Compose files for image pinning, layer order, PID 1, numeric UID, memory and log caps, health gating, and secret handling.
- Verifies diagnoses against the documented exit-code table, including checking `.State.OOMKilled` for exit code 137.
- Checks deploys for a recorded digest and destructive commands for evidence and confirmation.
- Defines a procedure, evidence checklist, and PASS/FAIL verdict format.

**关键词**: Docker, Verification, Checker, Checks, skill, outputs, against, rules

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/docker-verification-checker)

---

## [5. Monday Verification Checker](https://clawhub.ai/arc-open-governance/monday-verification-checker)

**Slug**: `monday-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies Monday.com GraphQL reads, mutations, approvals, target IDs, column values, response errors, and pagination before results are trusted.

**中文介绍**: Verifies Monday.com GraphQL reads, mutations, approvals, target IDs, column values, response errors, and pagination before results are trusted.

Latest changelog:
- Adds a Monday.com verification skill that checks GraphQL reads versus mutations from the request body, not the HTTP method.
- Requires re-reading board and item state after writes, including column values, and checking approvals for mutations.
- Adds pagination checks so inventory claims are based on every page through the final cursor.
- Covers wrong targets, encoding failures, partial mutation errors, and unconfirmed deletions with a structured PASS/FAIL verdict.

**关键词**: Monday, Verification, Checker, Verifies, Monday.com, GraphQL, reads, mutations

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/monday-verification-checker)

---

## [6. File Manager Verification Checker](https://clawhub.ai/arc-open-governance/file-manager-verification-checker)

**Slug**: `file-manager-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies File Manager previews, confirmations, renames, duplicate handling, and sync results against surviving files and run records; it does not modify files.

**中文介绍**: Verifies File Manager previews, confirmations, renames, duplicate handling, and sync results against surviving files and run records; it does not modify files.

Latest changelog:
- Introduces verification checks for File Manager organize, rename, deduplicate, and sync runs.
- Requires matching dry-run previews, confirmed execution scope, and evidence such as file mappings and hash samples.
- Flags risks including false duplicate deletion, rename collisions, unsafe mirror syncs, and claims of unimplemented features.
- Defines PASS/FAIL verdicts and limits when deleted files have no surviving copy or backup.

**关键词**: File, Manager, Verification, Checker, Verifies, previews, confirmations, renames

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/file-manager-verification-checker)

---

## [7. Xurl Verification Checker](https://clawhub.ai/arc-open-governance/xurl-verification-checker)

**Slug**: `xurl-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Checks Xurl analyses against supplied Twitter material, verifying evidence, niche focus, pain-point recurrence, lead signals, and engagement data.

**中文介绍**: Checks Xurl analyses against supplied Twitter material, verifying evidence, niche focus, pain-point recurrence, lead signals, and engagement data.

Latest changelog:
- Added `xurl-verification-checker` v1.0.0 to verify that Xurl outputs are grounded in supplied Twitter material and stay within the WordPress and Shopify focus.
- Checks for invented engagement data, unsupported pain-point patterns or lead claims, off-niche angles, misread thread performance, and mismatched author voice.
- Requires source inventories, evidence for claims, recurrence counts, lead signals, and a PASS/FAIL verdict with unsupported claims recorded.
- Verification only: it does not perform Xurl’s analysis or write to the subject skill’s files.

**关键词**: Xurl, Verification, Checker, Checks, analyses, against, supplied, Twitter

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/xurl-verification-checker)

---

## [8. Things Mac Verification Checker](https://clawhub.ai/arc-open-governance/things-mac-verification-checker)

**Slug**: `things-mac-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies Things Mac add and update claims against the local database, checking todo fields, UUID targeting, authentication, and read freshness.

**中文介绍**: Verifies Things Mac add and update claims against the local database, checking todo fields, UUID targeting, authentication, and read freshness.

Latest changelog:
Introduces Things Mac Verification Checker 1.0.0, a verification-only skill for checking Things Mac results against the local Things database.

- Verifies added and updated todos, including title, list, dates, deadline, tags, and update target UUID.
- Treats dry runs as previews, not completed writes.
- Checks database access and freshness, and reports unconfirmed fields as unverified.
- Defines a PASS/FAIL verdict format and evidence to retain.

**关键词**: Things, Mac, Verification, Checker, Verifies, add, update, claims

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/things-mac-verification-checker)

---

## [9. Feishu Doc Manager Verification Checker](https://clawhub.ai/arc-open-governance/feishu-doc-manager-verification-checker)

**Slug**: `feishu-doc-manager-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies published Feishu docs against source Markdown, checking rendering, tables, split boundaries, document identity, and approved collaborator permissions.

**中文介绍**: Verifies published Feishu docs against source Markdown, checking rendering, tables, split boundaries, document identity, and approved collaborator permissions.

Latest changelog:
- Introduces a verification checker for Feishu Doc Manager publications.
- Checks rendered content, table rows, split boundaries, target document identity, and approved collaborator permissions.
- Requires read-back evidence before passing; flags overwrite risks and stale source content.
- Provides a pass/fail verdict format and documents verification limits.

**关键词**: Feishu, Doc, Manager, Verification, Checker, Verifies, published, docs

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/feishu-doc-manager-verification-checker)

---

## [10. X Search Verification Checker](https://clawhub.ai/arc-open-governance/x-search-verification-checker)

**Slug**: `x-search-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies X search citations, handle and date filters, media flags, and whether summaries accurately reflect cited posts.

**中文介绍**: Verifies X search citations, handle and date filters, media flags, and whether summaries accurately reflect cited posts.

Latest changelog:
- Added a checker for X Search results that verifies citations, filters, date ranges, and summary fidelity.
- Added checks for unsupported media claims and broad consensus language that exceeds the cited author count.
- Defined a PASS/FAIL verdict format and documented limitations, including inaccessible or deleted posts.
- Included a worked example showing how to flag filter violations and summary drift.

**关键词**: Search, Verification, Checker, Verifies, citations, handle, date, filters

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/x-search-verification-checker)

---

## [11. Image Generation Cellcog Verification Checker](https://clawhub.ai/arc-open-governance/image-generation-cellcog-verification-checker)

**Slug**: `image-generation-cellcog-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Checks CellCog image outputs against the brief for count, dimensions, format, style, consistency, reference fidelity, and appropriate chat mode and tier.

**中文介绍**: Checks CellCog image outputs against the brief for count, dimensions, format, style, consistency, reference fidelity, and appropriate chat mode and tier.

Latest changelog:
- Added a verification checker for CellCog image-generation outputs.
- Covers requested file count, dimensions, aspect ratio, format, style, consistency, references, edits, and chat mode/tier.
- Defines evidence-gathering steps, a pass/fail verdict format, and verification limits.

**关键词**: Image, Generation, Cellcog, Verification, Checker, Checks, outputs, against

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/image-generation-cellcog-verification-checker)

---

## [12. Gcalcli Calendar Verification Checker](https://clawhub.ai/arc-open-governance/gcalcli-calendar-verification-checker)

**Slug**: `gcalcli-calendar-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies gcalcli calendar answers and actions against requested time windows, event matching, overlap checks, command usage, and post-delete reads.

**中文介绍**: Verifies gcalcli calendar answers and actions against requested time windows, event matching, overlap checks, command usage, and post-delete reads.

Latest changelog:
Initial release of gcalcli-calendar-verification-checker.

- Adds checks for agenda time windows, event matching, create overlap preflights, and appropriate create methods.
- Requires post-delete agenda reads to verify claimed deletions.
- Reviews command flag placement and calendar scope.
- Defines PASS/FAIL verdicts and documents verification limits.

**关键词**: Gcalcli, Calendar, Verification, Checker, Verifies, answers, actions, against

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/gcalcli-calendar-verification-checker)

---

## [13. Ui Ux Design Verification Checker](https://clawhub.ai/arc-open-governance/ui-ux-design-verification-checker)

**Slug**: `ui-ux-design-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies a UI/UX implementation against its design guide’s contrast, spacing, typography, responsive layout, focus, token, and animation rules.

**中文介绍**: Verifies a UI/UX implementation against its design guide’s contrast, spacing, typography, responsive layout, focus, token, and animation rules.

Latest changelog:
Introduces a verification-only checker for interfaces built with the UI/UX Design Guide.

- Checks contrast, 8px spacing, typography, responsive breakpoints, design tokens, keyboard focus, and animation rules against the guide’s stated requirements.
- Defines an evidence-gathering procedure and a PASS/FAIL verdict format.
- Clarifies the checker’s limits, including that it does not assess design quality or perform a full accessibility audit.

**关键词**: Ui, Ux, Design, Verification, Checker, Verifies, implementation, against

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/ui-ux-design-verification-checker)

---

## [14. Mx Macro Data Verification Checker](https://clawhub.ai/arc-open-governance/mx-macro-data-verification-checker)

**Slug**: `mx-macro-data-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies mx-macro-data queries, output files, completeness reviews, refill history, and API key handling against the skill’s requirements.

**中文介绍**: Verifies mx-macro-data queries, output files, completeness reviews, refill history, and API key handling against the skill’s requirements.

Latest changelog:
- Adds a verification-only checker for Global Macro Database Assistant outputs.
- Checks query specificity, required filenames and descriptions, and completeness by region, indicator, and frequency.
- Verifies refill attempts and requires remaining gaps to be reported after up to five retries.
- Adds checks for exposed `EM_API_KEY` values and provides a standard pass/fail verdict format.

**关键词**: Mx, Macro, Data, Verification, Checker, Verifies, mx-macro-data, queries

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/mx-macro-data-verification-checker)

---

## [15. Computer Use Verification Checker](https://clawhub.ai/arc-open-governance/computer-use-verification-checker)

**Slug**: `computer-use-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies Computer Use actions against screenshots, coordinates, focus, desktop service health, and Chrome sandbox settings; reports evidence-based pass or fail.

**中文介绍**: Verifies Computer Use actions against screenshots, coordinates, focus, desktop service health, and Chrome sandbox settings; reports evidence-based pass or fail.

Latest changelog:
Initial release of computer-use-verification-checker.

- Checks that claimed GUI actions are supported by post-action screenshots, coordinates stay within the 1024×768 frame, and typed text reaches the intended field.
- Verifies desktop service health, XFCE state, and Chrome sandbox flag usage.
- Provides a pass/fail verdict and checks the current desktop against the claimed end state.
- Documents verification limits, including that screenshots cannot prove server-side results or reveal actions between captures.

**关键词**: Computer, Use, Verification, Checker, Verifies, actions, against, screenshots

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/computer-use-verification-checker)

---

## [16. News Aggregator Verification Checker](https://clawhub.ai/arc-open-governance/news-aggregator-verification-checker)

**Slug**: `news-aggregator-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Checks a News Aggregator digest for working, accurate links, timely articles, duplicates, source-list compliance, credible sourcing, and faithful summaries.

**中文介绍**: Checks a News Aggregator digest for working, accurate links, timely articles, duplicates, source-list compliance, credible sourcing, and faithful summaries.

Latest changelog:
- Introduces a checker for News Aggregator digests that verifies links, article titles and sources, timestamps, duplicates, summary claims, and required output fields.
- Flags sources outside the named source list and caution-tier material that is not visibly marked.
- Defines a PASS/FAIL verdict format and documents the checker’s limitations.

**关键词**: News, Aggregator, Verification, Checker, Checks, digest, working, accurate

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/news-aggregator-verification-checker)

---

## [17. Pipedrive Api Verification Checker](https://clawhub.ai/arc-open-governance/pipedrive-api-verification-checker)

**Slug**: `pipedrive-api-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies Pipedrive run data against the intended active Maton connection, checks record read-backs and approval for each write, and flags unapproved policy o...

**中文介绍**: Verifies Pipedrive run data against the intended active Maton connection, checks record read-backs and approval for each write, and flags unapproved policy o...

Latest changelog:
Introduces the first version of a Pipedrive API verification checker.

- Checks that reported data came from the intended active Maton connection and matches records read back from Pipedrive.
- Matches each CRM write to explicit user approval and flags unapproved writes or duplicate creations on retry.
- Checks connection access policies and trigger destinations for unapproved changes or forwarding.
- Defines a PASS/FAIL verdict format and documents the checker’s limits.

**关键词**: Pipedrive, Api, Verification, Checker, Verifies, run, data, against

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/pipedrive-api-verification-checker)

---

## [18. Sleek Design Mobile Apps Verification Checker](https://clawhub.ai/arc-open-governance/sleek-design-mobile-apps-verification-checker)

**Slug**: `sleek-design-mobile-apps-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies Sleek mobile app design runs, screen operations, screenshots, project selection, retries, and API host and scope compliance before results are trusted.

**中文介绍**: Verifies Sleek mobile app design runs, screen operations, screenshots, project selection, retries, and API host and scope compliance before results are trusted.

Latest changelog:
- Adds a verification-only checker for sleek-design-mobile-apps runs.
- Checks that runs completed, reported screens match recorded operations and components, and required screenshots were delivered.
- Audits project selection, retries and conflicts, API host, and key scopes.
- Defines a PASS/FAIL verdict format and clarifies verification limits.

**关键词**: Sleek, Design, Mobile, Apps, Verification, Checker, Verifies, app

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/sleek-design-mobile-apps-verification-checker)

---

## [19. Self Improving Proactive Agent Verification Checker](https://clawhub.ai/arc-open-governance/self-improving-proactive-agent-verification-checker)

**Slug**: `self-improving-proactive-agent-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Audits a self-improving agent’s memory evidence, promotion and decay rules, session state, proactive actions, recovery order, and secret handling without mod...

**中文介绍**: Audits a self-improving agent’s memory evidence, promotion and decay rules, session state, proactive actions, recovery order, and secret handling without mod...

Latest changelog:
Introduces a verification-only checker for Self-Improving Proactive Agent.

- Traces memory lessons to explicit corrections, preferences, or repeated workflows.
- Checks promotion, decay, session-state fields, and recovery order against the stated rules.
- Audits proactive actions for required user approval and scans memory stores for credentials.
- Reports a PASS or FAIL verdict with evidence; it does not modify the subject skill’s files.

**关键词**: Agent, Self, Improving, Proactive, Verification, Checker, Audits, self-improving

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/self-improving-proactive-agent-verification-checker)

---

## [20. Crypto Market Data Verification Checker](https://clawhub.ai/arc-open-governance/crypto-market-data-verification-checker)

**Slug**: `crypto-market-data-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies crypto market data outputs by checking asset IDs, currencies, parameters, timestamps, OHLC resolution, rankings, and rate limits.

**中文介绍**: Verifies crypto market data outputs by checking asset IDs, currencies, parameters, timestamps, OHLC resolution, rankings, and rate limits.

Latest changelog:
Initial release of the crypto market data verification checker.

- Checks coin IDs, currencies, chart ranges and resolution, leaderboard paging, and request rates against the subject skill’s documented behavior.
- Re-fetches a price and checks timestamps and session status to flag potentially stale or incomplete data.
- Provides a PASS/FAIL verdict and documents what the checker cannot verify.

**关键词**: Crypto, Market, Data, Verification, Checker, Verifies, outputs, checking

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/crypto-market-data-verification-checker)

---

## [21. Google Calendar Verification Checker](https://clawhub.ai/arc-open-governance/google-calendar-verification-checker)

**Slug**: `google-calendar-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies Google Calendar listings and changes by reading events back, checking calendar, times, attendees, scope, and query window without making changes.

**中文介绍**: Verifies Google Calendar listings and changes by reading events back, checking calendar, times, attendees, scope, and query window without making changes.

Latest changelog:
Introduces the first version of Google Calendar Verification Checker, which checks calendar results before they’re trusted.

- Verifies listings against an explicit time window and checks added or updated events by reading them back.
- Checks event details including calendar ID, title, times in the user’s local terms, attendees, and update or delete scope.
- Flags risks such as wrong calendars, timezone shifts, incorrect event IDs, missing attendees, and unchecked errors.
- Limits verification to what the API reports at check time; it cannot confirm invitees received invitations or assess whether an event should exist.

**关键词**: Google, Calendar, Verification, Checker, Verifies, listings, changes, reading

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/google-calendar-verification-checker)

---

## [22. Google Play Verification Checker](https://clawhub.ai/arc-open-governance/google-play-verification-checker)

**Slug**: `google-play-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Independently checks Google Play skill output for the intended active connection, correct package data, fresh authentication, and explicit approval of every...

**中文介绍**: Independently checks Google Play skill output for the intended active connection, correct package data, fresh authentication, and explicit approval of every...

Latest changelog:
Adds an independent verification checker for google-play runs.

- Verifies the active Maton connection, authentication, access policy, and exact package name used.
- Rechecks in-app product, subscription, and review data against the run’s output.
- Matches every write to explicit prior user approval and checks any touched triggers and destinations.
- Cross-checks gateway errors and provides a PASS/FAIL verdict with evidence.

**关键词**: Google, Play, Verification, Checker, Independently, checks, skill, output

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/google-play-verification-checker)

---

## [23. Document Pro Verification Checker](https://clawhub.ai/arc-open-governance/document-pro-verification-checker)

**Slug**: `document-pro-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Checks Document Pro summaries against source documents, verifying coverage, page counts, tables, and traceable facts, while flagging extraction gaps and unsu...

**中文介绍**: Checks Document Pro summaries against source documents, verifying coverage, page counts, tables, and traceable facts, while flagging extraction gaps and unsu...

Latest changelog:
Version 1.0.0 — Initial release

- Adds a verification checker for Document Pro outputs across supported document formats.
- Provides checks for source traceability, page or slide coverage, table alignment, scanned pages, and format claims.
- Defines a PASS/FAIL verdict format and documents the checker’s limits.

**关键词**: Document, Pro, Verification, Checker, Checks, summaries, against, documents

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/document-pro-verification-checker)

---

## [24. Linear Verification Checker](https://clawhub.ai/arc-open-governance/linear-verification-checker)

**Slug**: `linear-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies Linear reports and changes against API readbacks, checking issue details, team mappings, standup counts, and Linear-derived branch names.

**中文介绍**: Verifies Linear reports and changes against API readbacks, checking issue details, team mappings, standup counts, and Linear-derived branch names.

Latest changelog:
Version 1.0.0 introduces verification for Linear reports and actions.

- Re-reads issues and checks reported status, assignee, priority, comments, and creation details against Linear.
- Refreshes team mappings and checks standup and project summaries against current API results.
- Verifies issue branch names against Linear’s branch command and checks the documented git workflow.
- Reports failures with a structured LINEAR-VERIFY verdict and evidence.

**关键词**: API, Linear, Verification, Checker, Verifies, reports, changes, against

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/linear-verification-checker)

---

## [25. Tushare Data Verification Checker](https://clawhub.ai/arc-open-governance/tushare-data-verification-checker)

**Slug**: `tushare-data-verification-checker`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Verifies Tushare outputs against documented rules for security codes, date windows, interfaces, segmented data, exports, and reporting; does not fetch data.

**中文介绍**: Verifies Tushare outputs against documented rules for security codes, date windows, interfaces, segmented data, exports, and reporting; does not fetch data.

Latest changelog:
- Adds a verification-only checker for Tushare data runs, covering security resolution, date windows, interfaces, fields, segmented pulls, exports, and summaries.
- Defines common failure modes, including ambiguous codes, silent window changes, missing segments, unsupported fields, misclassified empty results, and investment advice.
- Provides a seven-step verification procedure and a PASS/FAIL verdict format.
- Documents the checker’s limits, including that it cannot validate Tushare’s upstream data or recover missing logs and segments.

**关键词**: Tushare, Data, Verification, Checker, Verifies, outputs, against, documented

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/tushare-data-verification-checker)

---

