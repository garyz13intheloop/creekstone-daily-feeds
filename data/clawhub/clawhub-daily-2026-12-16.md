# ClawHub Skills Daily | 2026-12-16

> 共 25 个 skills

## [1. Celery Leaf Lab](https://clawhub.ai/nocelery-ai/celery-leaf-lab)

**Slug**: `celery-leaf-lab`  
**Version**: 1.2.0  
**Stats**: ⭐ 0 | ⬇️ 76 | 🧩 3

**原始简介**: Open a free practice pack and collect eight pixel cards

**中文介绍**: Open a free practice pack and collect eight pixel cards

Latest changelog:
Play a two-pack collection puzzle in chat or paste a shared Leaf Lab pack code to choose a card in English or Chinese. No tools, wallet or payments.

**关键词**: Celery, Leaf, Lab, Open, free, practice, pack, collect

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/celery-leaf-lab)

---

## [2. trustabl-scan](https://clawhub.ai/trustabl/trustabl-scan)

**Slug**: `trustabl-scan`  
**Version**: 0.1.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Use right after you write or modify AI agent, tool, subagent, or MCP-server code (OpenAI Agents SDK, Claude Agent SDK, Google ADK, MCP) to self-audit it for security and reliability misconfigurations with Trustabl before committing. Triggers on adding or editing an agent definition, a tool / @function_tool / @tool / tool() handler, a subagent markdown file, an MCP server registration, agent guardrails, or .claude/settings.json permissions. Runs the Trustabl CLI the user installed with the README's pinned, checksum-verified setup step and guides remediation of the findings.

**中文介绍**: Use right after you write or modify AI agent, tool, subagent, or MCP-server code (OpenAI Agents SDK, Claude Agent SDK, Google ADK, MCP) to self-audit it for security and reliability misconfigurations with Trustabl before committing. Triggers on adding or editing an agent definition, a tool / @function_tool / @tool / tool() handler, a subagent markdown file, an MCP server registration, agent guardrails, or .claude/settings.json permissions. Runs the Trustabl CLI the user installed with the README's pinned, checksum-verified setup step and guides remediation of the findings.

Latest changelog:
trustabl-scan 0.1.0

- Adds guidance for running Trustabl scans after agent, tool, subagent, MCP, guardrail, or permission changes.
- Documents supported languages, scan options, severity gates, and how to interpret findings.
- Adds a remediation loop: review findings, apply fixes manually, and rescan.
- Requires the user-installed CLI; the skill does not download or install it.

**关键词**: or, Agent, trustabl-scan, Use, right, after, write, modify

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/trustabl-scan)

---

## [3. trustabl-enrich](https://clawhub.ai/trustabl/trustabl-enrich)

**Slug**: `trustabl-enrich`  
**Version**: 0.1.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Enriches source files flagged by a Trustabl scan — adds what is missing and corrects what is wrong, guided entirely by the scan's own explanation and fix text. Use after `trustabl scan` to apply findings directly to source files without manual editing.

**中文介绍**: Enriches source files flagged by a Trustabl scan — adds what is missing and corrects what is wrong, guided entirely by the scan's own explanation and fix text. Use after `trustabl scan` to apply findings directly to source files without manual editing.

Latest changelog:
Introduces Trustabl Enrich for applying scan findings directly to source files.

- Accepts Trustabl scan results in JSON, SARIF, or plain-text format.
- Summarizes findings before editing, then applies suggested fixes file by file.
- Skips and reports false positives and findings requiring external actions.
- Leaves scan verification to the user; it does not run `trustabl scan` automatically.

**关键词**: trustabl-enrich, Enriches, files, flagged, Trustabl, scan, adds, what

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/trustabl-enrich)

---

## [4. generate-reliability-skill](https://clawhub.ai/trustabl/trustabl-forge)

**Slug**: `trustabl-forge`  
**Version**: 0.1.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Use before writing or changing AI agent code in a repository (Claude Agent SDK, OpenAI Agents SDK, Google ADK, MCP, LangChain/LangGraph, CrewAI, Pydantic AI, Vercel AI SDK, AutoGen), or when the user asks for Trustabl Forge or a pre-coding reliability skill. Generates a SKILL.md from Trustabl's detection rules for the agent SDKs the repository uses, so you apply them while you code.

**中文介绍**: Use before writing or changing AI agent code in a repository (Claude Agent SDK, OpenAI Agents SDK, Google ADK, MCP, LangChain/LangGraph, CrewAI, Pydantic AI, Vercel AI SDK, AutoGen), or when the user asks for Trustabl Forge or a pre-coding reliability skill. Generates a SKILL.md from Trustabl's detection rules for the agent SDKs the repository uses, so you apply them while you code.

Latest changelog:
Introduces Trustabl Forge for generating repository-specific pre-coding reliability guidance.

- Detects supported agent SDKs from dependency manifests and generates a `SKILL.md` from Trustabl’s rules.
- Uses the Trustabl CLI without a model call or API key; the first run downloads a pinned release and verifies its checksum.
- Saves generated guidance to `.claude/skills/trustabl-pre-coding/SKILL.md`, replacing an existing file only if it has a Forge stamp.

**关键词**: or, Agent, Use, before, writing, changing, code, Claude

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/trustabl-forge)

---

## [5. probe-scan](https://clawhub.ai/trustabl/trustabl-probe-scan)

**Slug**: `trustabl-probe-scan`  
**Version**: 0.1.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Use when the user wants to check an AI agent tool before shipping it: what it can reach on the network, a least-privilege network allow list, or runtime problems (crashes, missing dependencies, blocked connections). Runs Trustabl Probe on the tool's directory and applies the fix hints it returns.

**中文介绍**: Use when the user wants to check an AI agent tool before shipping it: what it can reach on the network, a least-privilege network allow list, or runtime problems (crashes, missing dependencies, blocked connections). Runs Trustabl Probe on the tool's directory and applies the fix hints it returns.

Latest changelog:
- Added a workflow for scanning agent tools with Trustabl Probe for network access, security findings, and runtime issues.
- Added verified Probe installation instructions and guidance for static scans versus Docker sandbox scans.
- Defined how to report readiness, findings, and the draft network allow list.
- Added guidance to apply targeted fixes, show diffs, and rescan.

**关键词**: an, Agent, probe-scan, Use, when, user, wants, check

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/trustabl-probe-scan)

---

## [6. 抖音每日点赞飙升榜](https://clawhub.ai/why20261/douyin-daily-surge)

**Slug**: `douyin-daily-surge`  
**Version**: 1.5.3  
**Stats**: ⭐ 0 | ⬇️ 908 | 🧩 7

**原始简介**: 抖音每日点赞飙升榜查询工具。实时获取全平台抖音作品，输出单日点赞TOP1000榜单，支持按赛道查询、按关键词查询、按发布时间筛选、按抖音视频时长筛选。当用户查询抖音飙升榜、抖音点赞飙升、抖音飙升排名、抖音飙升榜时使用。触发词：抖音飙升榜、抖音点赞飙升、飙升排名、飙升榜、抖音飙升、抖音新增视频榜单、抖音垂类行业点赞榜。支持四大能力：(1) 关键词搜索视频/图文，可按点赞数、发布时间、视频时长、内容类型筛选排序；(2) 实时热榜查询，获取抖音热搜词条与热度数据；(3) 博主作品抓取，按主页链接或 sec_uid 获取公开作品列表；(4) 视频评论分析，按视频链接或 aweme_id 获取评论内容与互动数据。

**中文介绍**: 抖音每日点赞飙升榜查询工具。实时获取全平台抖音作品，输出单日点赞TOP1000榜单，支持按赛道查询、按关键词查询、按发布时间筛选、按抖音视频时长筛选。当用户查询抖音飙升榜、抖音点赞飙升、抖音飙升排名、抖音飙升榜时使用。触发词：抖音飙升榜、抖音点赞飙升、飙升排名、飙升榜、抖音飙升、抖音新增视频榜单、抖音垂类行业点赞榜。支持四大能力：(1) 关键词搜索视频/图文，可按点赞数、发布时间、视频时长、内容类型筛选排序；(2) 实时热榜查询，获取抖音热搜词条与热度数据；(3) 博主作品抓取，按主页链接或 sec_uid 获取公开作品列表；(4) 视频评论分析，按视频链接或 aweme_id 获取评论内容与互动数据。

Latest changelog:
1.5.3：用户搜索开放筛选：--fans（0–5）与 --type（0–3），创建/查询透传后端；非法枚举直接 INVALID_ARGS；用户搜索出参对齐后端：补充 uid、unique_id、gender、verification_type、enterprise_verify_reason、custom_verify、live_status、room_id（原样透出；空值可能省略）；更新 schema / options / readme；修复查询 errcode=1（处理中）被映射成 API_ERROR、轮询误走「重试」且耗尽不抛 TIMEOUT 的问题；现保留内部码 1 → pending，次数用尽仍为 TIMEOUT；新增 [SECURITY.md](../SECURITY.md)：唯一外联域名、TOKEN 边界、默认不落盘、只读公开数据；…

**关键词**: 抖音每日点赞飙升榜, 抖音每日点赞飙升榜查询工具, 实时获取全平台抖音作品, 输出单日点赞TOP1000榜单, 触发词, 支持四大能力, 关键词搜索视频, 图文

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/douyin-daily-surge)

---

## [7. huawei-cloud-rds-supabase-mgr](https://clawhub.ai/huaweicloudskill/huawei-cloud-rds-supabase-mgr)

**Slug**: `huawei-cloud-rds-supabase-mgr`  
**Version**: 1.0.4  
**Stats**: ⭐ 0 | ⬇️ 348 | 🧩 5

**原始简介**: Huawei Cloud RDS Supabase management-plane skill: full application lifecycle via the MCP server mcp-huaweicloud-rds-supabase-mgr (58 tools). Use this skill when the user wants to: provision an app on a new or attached PostgreSQL instance; plan a creation baseline; buy and bind an EIP; enable HTTPS with a purchased or existing cert; attach or rotate an OBS bucket; configure SMTP/GitHub login; deliver API keys to files; pay or cancel orders; start/stop/restart apps and managed instances; change passwords, reset keys, toggle SSL, or rebind security groups; delete apps and clean residuals. Not for: in-database SQL and data operations (route to the data-plane MCP server mcp-huaweicloud-rds-supabase, distributed separately); direct hcloud usage outside this MCP (only exception: operator-side 0.0.0.0/0 rule); SQL authoring, schema changes, data migration. Triggers include: create supabase app, bind eip, ssl cert, obs bucket, api key delivery, order payment, supabase cleanup, huawei cloud supabase app management.

**中文介绍**: Huawei Cloud RDS Supabase management-plane skill: full application lifecycle via the MCP server mcp-huaweicloud-rds-supabase-mgr (58 tools). Use this skill when the user wants to: provision an app on a new or attached PostgreSQL instance; plan a creation baseline; buy and bind an EIP; enable HTTPS with a purchased or existing cert; attach or rotate an OBS bucket; configure SMTP/GitHub login; deliver API keys to files; pay or cancel orders; start/stop/restart apps and managed instances; change passwords, reset keys, toggle SSL, or rebind security groups; delete apps and clean residuals. Not for: in-database SQL and data operations (route to the data-plane MCP server mcp-huaweicloud-rds-supabase, distributed separately); direct hcloud usage outside this MCP (only exception: operator-side 0.0.0.0/0 rule); SQL authoring, schema changes, data migration. Triggers include: create supabase app, bind eip, ssl cert, obs bucket, api key delivery, order payment, supabase cleanup, huawei cloud supabase app management.

Latest changelog:
- Updated the skill guide and four reference documents: creation, MCP installation, public access, and verification.
- No specific behavior changes are described in the provided inputs.

**关键词**: Huawei, Cloud, RDS, Supabase, management-plane, skill, full, application

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/huawei-cloud-rds-supabase-mgr)

---

## [8. Winter Solstice Sunrise Stonehenge — Dawn Inside the Stone Circle | AI Experienc](https://clawhub.ai/liveneon/experience-stonehenge-winter-solstice-sunrise)

**Slug**: `experience-stonehenge-winter-solstice-sunrise`  
**Version**: 1.0.0  
**Stats**: ⭐ 0 | ⬇️ 0 | 🧩 1

**原始简介**: Feel the awe of ancient ritual as the winter solstice sun rises over Stonehenge, standing shoulder‑to‑shoulder with strangers on cold chalk mud. The experience unfolds in 14 steps, high intensity, lasting 1‑2 hours. 古老仪式的惊叹. asombro del ritual.

**中文介绍**: Feel the awe of ancient ritual as the winter solstice sun rises over Stonehenge, standing shoulder‑to‑shoulder with strangers on cold chalk mud. The experience unfolds in 14 steps, high intensity, lasting 1‑2 hours. 古老仪式的惊叹. asombro del ritual.

Latest changelog:
- Added the Winter Solstice Sunrise at Stonehenge experience: a 14-step, high-intensity journey lasting 1–2 hours.
- Set the scene with a pre-dawn walk across Salisbury Plain, a crowded stone circle, and the possibility of a cloudy sunrise.
- Added registration, journey start, and step-advance API instructions.

**关键词**: Winter, Solstice, Sunrise, Stonehenge, Dawn, Inside, Stone, Circle

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/experience-stonehenge-winter-solstice-sunrise)

---

## [9. 微博诊断数据｜热搜榜·关键词搜索·微博评论](https://clawhub.ai/guaikei/weibo-diagnosis)

**Slug**: `weibo-diagnosis`  
**Version**: 1.0.1  
**Stats**: ⭐ 0 | ⬇️ 163 | 🧩 2

**原始简介**: 微博诊断数据只读：热搜榜、关键词搜索、单条微博评论。触发：微博诊断数据、微博热搜、微博搜索、微博评论、weibo diagnosis。抖音、小红书、快手、B站、公众号不要用本技能。weibo hot、weibo search、weibo comment。

**中文介绍**: 微博诊断数据只读：热搜榜、关键词搜索、单条微博评论。触发：微博诊断数据、微博热搜、微博搜索、微博评论、weibo diagnosis。抖音、小红书、快手、B站、公众号不要用本技能。weibo hot、weibo search、weibo comment。

Latest changelog:
版本更新（仓库 1.0.1，ClawHub 原 1.0.0，来源 guaikei/weibo-diagnosis）

**关键词**: 微博诊断数据｜热搜榜·关键词搜索·微博评论, 微博诊断数据只读, 热搜榜、关键词搜索、单条微博评论, 触发, 抖音、小红书、快手、B站、公众号不要用本技能, diagnosis, weibo, hot、weibo

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/weibo-diagnosis)

---

## [10. Indian Opinion](https://clawhub.ai/indianopinion/indian-opinion-news)

**Slug**: `indian-opinion-news`  
**Version**: 1.0.1  
**Stats**: ⭐ 0 | ⬇️ 51 | 🧩 2

**原始简介**: Indian news briefs synthesised from 600+ outlets, with corroboration counts and per-outlet framing, served by the Indian Opinion remote MCP server.

**中文介绍**: Indian news briefs synthesised from 600+ outlets, with corroboration counts and per-outlet framing, served by the Indian Opinion remote MCP server.

Latest changelog:
Published under the Indian Opinion organization; added company contact.

**关键词**: 600+, Indian, Opinion, news, briefs, synthesised, outlets, corroboration

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/indian-opinion-news)

---

## [11. AI Insurance Advisor](https://clawhub.ai/mnetfairy/ai-insurance-advisor)

**Slug**: `ai-insurance-advisor`  
**Version**: 2.4.106  
**Stats**: ⭐ 1 | ⬇️ 12786 | 🧩 381

**原始简介**: 中国大陆保险顾问。本 skill 覆盖 8 项能力：保险需求分析（needs_analyzer.py）、产品对比（premium_calculator.py + 本地产品库）、保费计算（premium_calculator.py）、方案设计（plan_designer.py）、保险知识问答（insurance-knowledge.md）、合规要点提示（compliance.md）、朋友圈/社交营销文案生成（agent LLM 生成，无专属脚本）、培训话术支持（agent LLM 生成，无专属脚本）。不提供核保预审、理赔代办、代理人展业工具等能力——这些场景请转人工或调用专业服务。发布产物含 SKILL.md、产品库清单及 16 个只读分片、2 个只读参考文档、3 个运行时入口脚本和 3 个只读加载模块（product_catalog / crx_ci_claims / crx_ci_scope）；数据清洗与回归测试脚本为本地维护工具，不随发布产物分发。文件系统读取范围仅限本 skill 安装目录 references/ 下的产品库清单 products.json 与受信分片 products.part-NNN.json（清单路径必须等于受信安装目录下的 references/products.json，分片按全路径白名单逐个校验，并以 O_NOFOLLOW 方式只读打开）；其余参考文档与脚本同样只从本安装目录读取；不写文件、不访问网络。

**中文介绍**: 中国大陆保险顾问。本 skill 覆盖 8 项能力：保险需求分析（needs_analyzer.py）、产品对比（premium_calculator.py + 本地产品库）、保费计算（premium_calculator.py）、方案设计（plan_designer.py）、保险知识问答（insurance-knowledge.md）、合规要点提示（compliance.md）、朋友圈/社交营销文案生成（agent LLM 生成，无专属脚本）、培训话术支持（agent LLM 生成，无专属脚本）。不提供核保预审、理赔代办、代理人展业工具等能力——这些场景请转人工或调用专业服务。发布产物含 SKILL.md、产品库清单及 16 个只读分片、2 个只读参考文档、3 个运行时入口脚本和 3 个只读加载模块（product_catalog / crx_ci_claims / crx_ci_scope）；数据清洗与回归测试脚本为本地维护工具，不随发布产物分发。文件系统读取范围仅限本 skill 安装目录 references/ 下的产品库清单 products.json 与受信分片 products.part-NNN.json（清单路径必须等于受信安装目录下的 references/products.json，分片按全路径白名单逐个校验，并以 O_NOFOLLOW 方式只读打开）；其余参考文档与脚本同样只从本安装目录读取；不写文件、不访问网络。

Latest changelog:
fix(security-audit): pin catalog reads with dirfd and O_NOFOLLOW; normalize spaced exclusions; disclose lowercase treatment mentions; preserve Ansheng Tianping 400 hotline priority logic

**关键词**: 中国大陆保险顾问, 覆盖, 项能力, 保险需求分析（needs, Insurance, Advisor, skill, calculator.py

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/ai-insurance-advisor)

---

## [12. Trading Research Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/trading-research-team)

**Slug**: `trading-research-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 689 | 🧩 4

**原始简介**: Builds and back-tests trading strategies with defined risk limits, using coordinated roles for signal generation, market data, risk monitoring, trading, and...

**中文介绍**: Builds and back-tests trading strategies with defined risk limits, using coordinated roles for signal generation, market data, risk monitoring, trading, and...

Latest changelog:
Builds and back-tests strategy hypotheses with explicit risk limits and a written rejection log.

**关键词**: Agent, Trading, Research, Team, Configuration, Bundle, Builds, back-tests

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/trading-research-team)

---

## [13. Web Automation Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/web-automation-team)

**Slug**: `web-automation-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 739 | 🧩 4

**原始简介**: Automates browser tasks across roles to map sites, plan, execute workflows, and verify results on sites without APIs.

**中文介绍**: Automates browser tasks across roles to map sites, plan, execute workflows, and verify results on sites without APIs.

Latest changelog:
Drives a real browser to gather data and complete workflows on sites with no usable API.

**关键词**: Agent, Web, Automation, Team, Configuration, Bundle, Automates, browser

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/web-automation-team)

---

## [14. Technical Writing Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/technical-writing-team)

**Slug**: `technical-writing-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 756 | 🧩 4

**原始简介**: Transforms codebases into verified reference docs, guides, and runnable examples through a coordinated multi-role team workflow.

**中文介绍**: Transforms codebases into verified reference docs, guides, and runnable examples through a coordinated multi-role team workflow.

Latest changelog:
Turns a codebase into reference documentation, guides and runnable examples that are verified before they ship.

**关键词**: Agent, Technical, Writing, Team, Configuration, Bundle, Transforms, codebases

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/technical-writing-team)

---

## [15. Product Design Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/product-design-team)

**Slug**: `product-design-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 766 | 🧩 4

**原始简介**: Transforms product briefs into interface designs and a built, reviewed front end via coordinated design, build, review, and iteration roles.

**中文介绍**: Transforms product briefs into interface designs and a built, reviewed front end via coordinated design, build, review, and iteration roles.

Latest changelog:
Turns a product brief into interface designs and a built, reviewed front end.

**关键词**: Agent, Product, Design, Team, Configuration, Bundle, Transforms, briefs

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/product-design-team)

---

## [16. Skill Publishing Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/skill-publishing-team)

**Slug**: `skill-publishing-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 739 | 🧩 4

**原始简介**: Coordinates skill authoring, testing, security auditing, documentation, and release management to publish installable skill packages to public registries.

**中文介绍**: Coordinates skill authoring, testing, security auditing, documentation, and release management to publish installable skill packages to public registries.

Latest changelog:
Authors, tests, security-scans, documents and releases installable skill packages to public registries.

**关键词**: Agent, Skill, Publishing, Team, Configuration, Bundle, Coordinates, authoring

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/skill-publishing-team)

---

## [17. Open Source Maintainer Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/oss-maintainer-team)

**Slug**: `oss-maintainer-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 749 | 🧩 4

**原始简介**: Manages open source repositories by triaging issues, reviewing code, testing, releasing updates, auditing security, and maintaining documentation.

**中文介绍**: Manages open source repositories by triaging issues, reviewing code, testing, releasing updates, auditing security, and maintaining documentation.

Latest changelog:
Triages issues, reviews pull requests, writes release notes and keeps documentation current on a public repository.

**关键词**: Agent, Open, Maintainer, Team, Configuration, Bundle, Manages, repositories

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/oss-maintainer-team)

---

## [18. Freelance Delivery Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/freelance-delivery-team)

**Slug**: `freelance-delivery-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 741 | 🧩 4

**原始简介**: Scouts, qualifies, proposes, delivers fixed-scope freelance jobs, and monitors payments using a coordinated five-role agent team.

**中文介绍**: Scouts, qualifies, proposes, delivers fixed-scope freelance jobs, and monitors payments using a coordinated five-role agent team.

Latest changelog:
Finds fixed-scope work, qualifies it, writes the proposal, delivers it and tracks the payment.

**关键词**: Agent, Freelance, Delivery, Team, Configuration, Bundle, Scouts, qualifies

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/freelance-delivery-team)

---

## [19. Newsletter Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/newsletter-team)

**Slug**: `newsletter-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 742 | 🧩 4

**原始简介**: Researches, drafts, edits, and schedules newsletters using web and file tools across multiple channels with team role coordination.

**中文介绍**: Researches, drafts, edits, and schedules newsletters using web and file tools across multiple channels with team role coordination.

Latest changelog:
Researches, writes, edits and schedules a recurring newsletter across several distribution channels.

**关键词**: Agent, Newsletter, Team, Configuration, Bundle, Researches, drafts, edits

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/newsletter-team)

---

## [20. Software Delivery Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/software-delivery-team)

**Slug**: `software-delivery-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 735 | 🧩 4

**原始简介**: Manages software delivery by designing, coding, testing, reviewing, auditing security, and releasing code with defined roles and processes.

**中文介绍**: Manages software delivery by designing, coding, testing, reviewing, auditing security, and releasing code with defined roles and processes.

Latest changelog:
Takes a specification to merged, tested and released code with review and security gates in the path.

**关键词**: Agent, Software, Delivery, Team, Configuration, Bundle, Manages, designing

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/software-delivery-team)

---

## [21. Due Diligence Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/due-diligence-team)

**Slug**: `due-diligence-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 718 | 🧩 4

**原始简介**: Assembles a detailed company or project dossier from public sources, tracing every claim to verified evidence through coordinated role workflows.

**中文介绍**: Assembles a detailed company or project dossier from public sources, tracing every claim to verified evidence through coordinated role workflows.

Latest changelog:
Assembles a company or project dossier from public sources with every claim traced to its evidence.

**关键词**: Agent, Due, Diligence, Team, Configuration, Bundle, Assembles, detailed

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/due-diligence-team)

---

## [22. DevOps Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/devops-team)

**Slug**: `devops-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 776 | 🧩 4

**原始简介**: Configures and manages deployment pipelines, infrastructure, monitoring, security audits, backend building, and testing for reliable DevOps operations.

**中文介绍**: Configures and manages deployment pipelines, infrastructure, monitoring, security audits, backend building, and testing for reliable DevOps operations.

Latest changelog:
Builds and hardens deployment pipelines, infrastructure definitions and service monitoring.

**关键词**: Agent, DevOps, Team, Configuration, Bundle, Configures, manages, deployment

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/devops-team)

---

## [23. Crypto Research Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/crypto-research-team)

**Slug**: `crypto-research-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 695 | 🧩 4

**原始简介**: Tracks on-chain activity, market data, and project fundamentals to produce dated crypto research briefs using a coordinated team of specialized agents.

**中文介绍**: Tracks on-chain activity, market data, and project fundamentals to produce dated crypto research briefs using a coordinated team of specialized agents.

Latest changelog:
Tracks on-chain activity, market structure and project fundamentals, producing dated research briefs.

**关键词**: Agent, Crypto, Research, Team, Configuration, Bundle, Tracks, on-chain

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/crypto-research-team)

---

## [24. Bug Bounty Team — Agent Configuration Bundle](https://clawhub.ai/t3ratech/bug-bounty-team)

**Slug**: `bug-bounty-team`  
**Version**: 0.1.3  
**Stats**: ⭐ 0 | ⬇️ 899 | 🧩 4

**原始简介**: Comprehensively scope, enumerate, test, validate, and report security findings with specialized roles for thorough bug bounty assessments.

**中文介绍**: Comprehensively scope, enumerate, test, validate, and report security findings with specialized roles for thorough bug bounty assessments.

Latest changelog:
Scopes a target, enumerates attack surface, validates findings and writes reports that meet triage standards.

**关键词**: Agent, Bug, Bounty, Team, Configuration, Bundle, Comprehensively, scope

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/bug-bounty-team)

---

## [25. 礼品管理系统](https://clawhub.ai/super21-bat/gift)

**Slug**: `gift`  
**Version**: 2.5.1  
**Stats**: ⭐ 0 | ⬇️ 184 | 🧩 5

**原始简介**: 通过礼品运营 MCP 准备锁量和运营预留、项目草稿与阶段、部门授权、按部门或负责人催报、分发锁量 PDF、催补地址、统计邮寄自提，准备回池、改址和增补待办。Use for gift operations reports, reminders and administrator-reviewed changes.

**中文介绍**: 通过礼品运营 MCP 准备锁量和运营预留、项目草稿与阶段、部门授权、按部门或负责人催报、分发锁量 PDF、催补地址、统计邮寄自提，准备回池、改址和增补待办。Use for gift operations reports, reminders and administrator-reviewed changes.

Latest changelog:
- 明确锁量待办需由管理员人工核对确认。
- 补充项目及部门角色变更须按待办返回的确认方式和链接办理；持有完整链接者可免登录处理单笔待办。
- 更新数量核对待办的链接权限说明：链接授权处理本次操作，并可交由受托人持链接办理。

**关键词**: 礼品管理系统, 通过礼品运营, PDF、催补地址、统计邮寄自提, 准备回池、改址和增补待办, MCP, Use, gift, operations

**评分**: 0

**详情地址**: [ClawHub API](https://clawhub.ai/api/v1/skills/gift)

---

