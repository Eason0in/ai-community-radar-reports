# AI Community Radar - 2026-12-18

> Generated: 2026-12-18T02:00:58.105Z
> Timezone: Asia/Taipei
> Active cutoff: updated since 2026-12-16; archived GitHub repos excluded; max stale age 2 days.

## 今日摘要

| 項目 | 結果 |
| --- | --- |
| 熱門 AI repo | 3 個 |
| MCP Registry 取樣 | 800 servers |
| 可能未上架候選 | 8 個 |
| 可實作工具建議 | 5 個 |

## GitHub 熱門 AI Repo Top 3

| # | Repo | Stars | Forks | Language | Updated |
| --- | --- | ---: | ---: | --- | --- |
| 1 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 324,394 | 47,427 | JavaScript | 2026-12-17T16:35:03Z |
| 2 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 273,950 | 62,560 | Python | 2026-12-18T01:57:38Z |
| 3 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 221,434 | 11,645 | TypeScript | 2026-12-17T21:55:43Z |

### 1. [affaan-m/ECC](https://github.com/affaan-m/ECC)

**可以做什麼**

The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

**解決什麼問題**

降低建置 AI agent、工具調用、任務規劃或多步驟自動化的成本。

**可貢獻切角**

可先做 read-only MCP companion 或文件搜尋工具，若 repo 沒有官方 MCP integration，這會是低風險且有社群價值的切入點。

**Topics**: `ai-agents`, `anthropic`, `claude`, `claude-code`, `developer-tools`, `llm`, `mcp`, `productivity`
**Glama 交叉查詢**: https://glama.ai/mcp/servers?q=ECC

### 2. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

**可以做什麼**

The agent that grows with you.

**解決什麼問題**

降低建置 AI agent、工具調用、任務規劃或多步驟自動化的成本。

**可貢獻切角**

可先做 read-only MCP companion 或文件搜尋工具，若 repo 沒有官方 MCP integration，這會是低風險且有社群價值的切入點。

**Topics**: `ai`, `ai-agent`, `ai-agents`, `anthropic`, `chatgpt`, `claude`, `claude-code`, `codex`
**Glama 交叉查詢**: https://glama.ai/mcp/servers?q=hermes-agent

### 3. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

**可以做什麼**

Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

**解決什麼問題**

降低建置 AI agent、工具調用、任務規劃或多步驟自動化的成本。

**可貢獻切角**

可先做 read-only MCP companion 或文件搜尋工具，若 repo 沒有官方 MCP integration，這會是低風險且有社群價值的切入點。

**Topics**: `ai`, `ai-agents`, `ai-crawler`, `ai-scraping`, `ai-search`, `crawler`, `data-extraction`, `html-to-markdown`
**Glama 交叉查詢**: https://glama.ai/mcp/servers?q=firecrawl

## MCP / Tool 社群機會

| 指標 | 值 |
| --- | --- |
| Registry sample | 800 servers |
| Active baseline since | 2026-12-16 |
| GitHub stale cutoff | 2 days |

### 可能還沒上官方 MCP Registry 的候選

#### 1. [@tanstack/ai-mcp](https://www.npmjs.com/package/@tanstack/ai-mcp)

| 欄位 | 內容 |
| --- | --- |
| 類型 | npm-package |
| 說明 | Host-side Model Context Protocol client for TanStack AI: discover and run MCP server tools, resources, and prompts in any adapter's chat() loop, with generated end-to-end types. |
| 為什麼值得看 | npm 上已有人釋出 MCP server / tool 相關 package，但在本次官方 MCP Registry 取樣中沒有命中，可確認是否適合整理、補文件或提交 registry。 |
| 下一步 | 確認 package 是否真的可用；若品質足夠，協助補 server.json、README install block、Glama/官方 registry 上架流程。 |
| Repo | [https://github.com/TanStack/ai](https://github.com/TanStack/ai) |

#### 2. [@copilotkit/mcp-apps-renderer](https://www.npmjs.com/package/@copilotkit/mcp-apps-renderer)

| 欄位 | 內容 |
| --- | --- |
| 類型 | npm-package |
| 說明 | Framework-agnostic MCP Apps host for CopilotKit - the app host protocol (ext-apps AppBridge), sandbox proxy, and shared renderer consumed by the React, Vue, and Angular frontends |
| 為什麼值得看 | npm 上已有人釋出 MCP server / tool 相關 package，但在本次官方 MCP Registry 取樣中沒有命中，可確認是否適合整理、補文件或提交 registry。 |
| 下一步 | 確認 package 是否真的可用；若品質足夠，協助補 server.json、README install block、Glama/官方 registry 上架流程。 |
| Repo | [https://github.com/CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) |

#### 3. [@kubb/mcp](https://www.npmjs.com/package/@kubb/mcp)

| 欄位 | 內容 |
| --- | --- |
| 類型 | npm-package |
| 說明 | MCP server for Kubb. Exposes code generation as a tool over the Model Context Protocol so AI assistants like Claude, Cursor, and other MCP-compatible clients can generate TypeScript types, clients, and more. |
| 為什麼值得看 | npm 上已有人釋出 MCP server / tool 相關 package，但在本次官方 MCP Registry 取樣中沒有命中，可確認是否適合整理、補文件或提交 registry。 |
| 下一步 | 確認 package 是否真的可用；若品質足夠，協助補 server.json、README install block、Glama/官方 registry 上架流程。 |
| Repo | [https://github.com/kubb-labs/kubb](https://github.com/kubb-labs/kubb) |

#### 4. [@capybara-hq/plugin-connector-mcp](https://www.npmjs.com/package/@capybara-hq/plugin-connector-mcp)

| 欄位 | 內容 |
| --- | --- |
| 類型 | npm-package |
| 說明 | MCP connector (connector@1): tools and resources of remote MCP servers over Streamable HTTP |
| 為什麼值得看 | npm 上已有人釋出 MCP server / tool 相關 package，但在本次官方 MCP Registry 取樣中沒有命中，可確認是否適合整理、補文件或提交 registry。 |
| 下一步 | 確認 package 是否真的可用；若品質足夠，協助補 server.json、README install block、Glama/官方 registry 上架流程。 |
| Repo | [https://github.com/capybara-hq/plugins](https://github.com/capybara-hq/plugins) |

#### 5. [@supabase/mcp-utils](https://www.npmjs.com/package/@supabase/mcp-utils)

| 欄位 | 內容 |
| --- | --- |
| 類型 | npm-package |
| 說明 | MCP utilities |
| 為什麼值得看 | npm 上已有人釋出 MCP server / tool 相關 package，但在本次官方 MCP Registry 取樣中沒有命中，可確認是否適合整理、補文件或提交 registry。 |
| 下一步 | 確認 package 是否真的可用；若品質足夠，協助補 server.json、README install block、Glama/官方 registry 上架流程。 |
| Repo | [https://github.com/supabase/mcp](https://github.com/supabase/mcp) |

#### 6. [molecule-dev/mlcl](https://github.com/molecule-dev/mlcl)

| 欄位 | 內容 |
| --- | --- |
| 類型 | github-repo |
| 說明 | Open-source CLI and MCP server for Molecule.dev. Find, add, wire, and swap composable packages across 12 backends, 13 frontends, and desktop from your terminal or any coding agent. |
| 為什麼值得看 | GitHub 上近 2 天仍有更新、且不是 archived 的 MCP 相關 repo，但在本次官方 MCP Registry 取樣中沒有命中。 |
| 下一步 | 先跑通 server、檢查工具 schema 描述，再幫作者補 registry submission 或整理成可安裝 npm package。 |

#### 7. [whiteknightonhorse/APIbase](https://github.com/whiteknightonhorse/APIbase)

| 欄位 | 內容 |
| --- | --- |
| 類型 | github-repo |
| 說明 | One MCP + REST endpoint to APIbase's live tool catalog (counts: https://apibase.pro/llms.txt), plus Integrator: an MCP storefront for any shop, paid by AI agents straight to the merchant wallet. No signup, no subscription, no API key to start — pay per call in USDC (x402 on Base or MPP on Tempo). |
| 為什麼值得看 | GitHub 上近 2 天仍有更新、且不是 archived 的 MCP 相關 repo，但在本次官方 MCP Registry 取樣中沒有命中。 |
| 下一步 | 先跑通 server、檢查工具 schema 描述，再幫作者補 registry submission 或整理成可安裝 npm package。 |

#### 8. [vishalbg02/AppWeft](https://github.com/vishalbg02/AppWeft)

| 欄位 | 內容 |
| --- | --- |
| 類型 | github-repo |
| 說明 | Local MCP server for Claude Code and Codex. Share a review thread, choose model and effort per request, and save reports or images. macOS and Windows, desktop and CLI. No extra API key. |
| 為什麼值得看 | GitHub 上近 2 天仍有更新、且不是 archived 的 MCP 相關 repo，但在本次官方 MCP Registry 取樣中沒有命中。 |
| 下一步 | 先跑通 server、檢查工具 schema 描述，再幫作者補 registry submission 或整理成可安裝 npm package。 |

### 建議可以實作的工具

#### 1. [affaan-m/ECC MCP companion](https://github.com/affaan-m/ECC)

**可以做什麼**

為 affaan-m/ECC 做一個 MCP companion，讓 agent 可以查詢專案能力、範例、設定檔、常見錯誤與 release note。

**為什麼有人會用**

熱門 AI repo 通常文件量大、設定組合多；MCP 化後可直接服務 Cursor、Claude Code、Codex、ChatGPT 等 agent 工作流。

**MVP**

先做 read-only tools：search_docs、list_examples、explain_config、troubleshoot_error；穩定後再補 scaffold 或 patch 類工具。

#### 2. [NousResearch/hermes-agent MCP companion](https://github.com/NousResearch/hermes-agent)

**可以做什麼**

為 NousResearch/hermes-agent 做一個 MCP companion，讓 agent 可以查詢專案能力、範例、設定檔、常見錯誤與 release note。

**為什麼有人會用**

熱門 AI repo 通常文件量大、設定組合多；MCP 化後可直接服務 Cursor、Claude Code、Codex、ChatGPT 等 agent 工作流。

**MVP**

先做 read-only tools：search_docs、list_examples、explain_config、troubleshoot_error；穩定後再補 scaffold 或 patch 類工具。

#### 3. [firecrawl/firecrawl MCP companion](https://github.com/firecrawl/firecrawl)

**可以做什麼**

為 firecrawl/firecrawl 做一個 MCP companion，讓 agent 可以查詢專案能力、範例、設定檔、常見錯誤與 release note。

**為什麼有人會用**

熱門 AI repo 通常文件量大、設定組合多；MCP 化後可直接服務 Cursor、Claude Code、Codex、ChatGPT 等 agent 工作流。

**MVP**

先做 read-only tools：search_docs、list_examples、explain_config、troubleshoot_error；穩定後再補 scaffold 或 patch 類工具。

#### 4. [MCP Registry Gap Finder](https://registry.modelcontextprotocol.io)

**可以做什麼**

每天比對 GitHub/npm 的 MCP 新專案與官方 registry / Glama 收錄狀態，產出可上架、可修文件、可合併同類工具清單。

**為什麼有人會用**

MCP 生態成長快，開發者需要有人把可用但沒被發現的工具整理出來。

**MVP**

把本報告的取樣邏輯抽成 MCP server，提供 find_unlisted_servers、score_listing_readiness、generate_submission_checklist。

#### 5. [Tool Definition Quality Linter](https://glama.ai/mcp/methodology)

**可以做什麼**

針對 MCP tools 的 description、input schema、side effects、readOnly/destructive/idempotent hints 做本機 lint。

**為什麼有人會用**

工具描述品質會直接影響 agent 是否敢用、會不會誤用；這是很多 MCP 專案都需要的貢獻。

**MVP**

先支援 JSON schema / FastMCP introspection output，輸出 GitHub PR comment 與修正文案建議。

## 今日行動清單

- [ ] 從候選清單挑 1 個項目人工確認是否真的未上官方 MCP Registry。
- [ ] 如果候選品質足夠，補 README install block、工具 schema 說明與 registry submission checklist。
- [ ] 從工具建議挑 1 個 read-only MVP，先做小範圍 prototype。

## 資料限制

- GitHub 熱門度以近期活躍且 stars 高的 AI topic repo 估算，不等同 GitHub Trending 官方頁面。
- 每日檢查排除 GitHub archived repos，以及超過 2 天沒有 pushed update 的 GitHub 項目。
- 官方 MCP Registry 以分頁取樣比對，未命中代表值得人工確認，不代表百分之百未上架。
- Glama 作為人工交叉檢查入口；若後續需要更精準，可再接 Glama public API 的完整查詢結果。

## Sources

- GitHub Search API: https://docs.github.com/en/rest/search/search#search-repositories
- npm Registry search API: https://registry.npmjs.org/-/v1/search
- Official MCP Registry API: https://registry.modelcontextprotocol.io/v0.1/servers
- Glama MCP directory: https://glama.ai/mcp/servers

