# dsh-plugins-index

Public plugin-market index (format 1) for [risaddex's DeepSeek Harness plugins](https://github.com/risaddex/dsh-plugins).

This repository contains only the generated index: the plugin sources stay in their own
repositories. It is public because the DSH plugin market fetches an index over plain
HTTP without credentials, while the plugin repositories are private.

| Plugin | Version | What it does |
| - | - | - |
| [@risaddex/dsh-plugin-ai-memory](https://github.com/risaddex/dsh-plugins) | 0.2.0 | Makes ai-memory the harness's global memory layer: runs its DSH lifecycle hooks for every session, forwards the session id to the MCP server so the scope is never guessed, and adds a left-sidebar panel with the inbox, the resolved scope and the connection settings. |
| [dsh-plugin-auto-review-allow](https://github.com/risaddex/dsh-plugins) | 0.2.0 | Exempt named tools from the experimental Auto review gate, with a reason per entry, plus per-session grants granted from a three-option card and revocable from settings. |
| [dsh-plugin-context-otel](https://github.com/risaddex/dsh-plugins) | 0.2.0 | Send one trace per turn to your OTLP collector: how big each request's context is, cache hit rate, tool result sizes and nested run_code calls. Sizes and names only, never content. |
| [dsh-plugin-guedder-toolset](https://github.com/risaddex/dsh-plugins) | 0.1.0 | Connects the Guedder toolset MCP server hosted on the Obot gateway. The gateway tools appear as mcp__guedder_toolset__* and the bearer token is kept in the credentials store (GUEDDER_MCP_TOKEN), never in configuration. |
| [dsh-plugin-langsmith](https://github.com/risaddex/dsh-plugins) | 0.2.0 | Traces every DeepSeek Harness turn, step, model call and tool call into LangSmith — prompts, tool results, token usage, subagent trees and subscription model/account labels. Configured from Settings → Plugins. |
| [dsh-plugin-ombrello-toolset](https://github.com/risaddex/dsh-plugins) | 0.1.0 | Connects the Ombrello toolset MCP server hosted on the Obot gateway and adds OAuth 2.0 sign-in with automatic token refresh. The gateway tools appear as mcp__ombrello_toolset__* and the bearer token is kept in the credentials store, never in configuration. |
| [dsh-plugin-pencil](https://github.com/risaddex/dsh-plugins) | 0.1.0 | Connects the Pencil app (pen.dev) over stdio MCP so the agent can read, generate and validate .pen designs in the document open in the app. The tools appear as mcp__pencil__get_app_state, get_style, read_skill, execute, browser and save. Requires Pen.app running; tool calls stay on this machine. |
| [dsh-plugin-pr-autofix](https://github.com/risaddex/dsh-plugins) | 0.4.1 | Watches the session's pull request on GitHub (github.com or Enterprise) or a self-hosted Gitea instance (gt CLI on Gitea 28+, tea fallback) and wakes the agent with a <ci-monitor-event> on CI failures, merge conflicts and new review comments. Adds a PR Auto-fix tab to the right sidebar; complements dsh-git-manager. |
| [dsh-plugin-prompt-map](https://github.com/risaddex/dsh-plugins) | 0.2.0 | Inspect prompt assembly for the current conversation, including subagent sessions. |
| [dsh-plugin-secure-env-ingress](https://github.com/risaddex/dsh-plugins) | 0.1.2 | One-use HTTPS forms that carry a secret from the human to the dsh-vault without ever entering chat, tool output or the model context. Adds secure_env_request / secure_env_await / secure_env_status / secure_env_cancel / secure_operation and writes through the vault's own tools, so its encryption and approval policy still apply. |
| [@risaddex/dsh-plugin-session-hover](https://github.com/risaddex/dsh-plugins) | 0.1.0 | Choose which context properties a Session's hover card shows. Each plugin registers its own property by id, and the ordered list is edited in Settings with search, or in this plugin's config. |
| [dsh-plugin-skill-installer](https://github.com/risaddex/dsh-plugins) | 0.1.0 | Search the Obot skill catalog and install a skill into the session checkout or globally, with install records and uninstall. |
| [dsh-plugin-tier-router](https://github.com/risaddex/dsh-plugins) | 0.3.0 | Tiered subagents: subagent_explore (low, read-only), subagent_implement (mid) and subagent_delegate, which picks the tier from the task with a write/shell guard and an optional model judge. A feedback ledger and an offline-tuned policy make the decision self-improving; the lead keeps the high tier and its prompt cache. |
| [@risaddex/dsh-plugin-tier-router](https://github.com/risaddex/dsh-plugins-index) | 0.4.0 | Tiered subagents: subagent_explore (low, read-only), subagent_implement (mid) and subagent_delegate, which picks the tier from the task with a write/shell guard and an optional model judge. A feedback ledger and an offline-tuned policy make the decision self-improving; the lead keeps the high tier and its prompt cache. |
| [dsh-plugin-tool-diet](https://github.com/risaddex/dsh-plugins) | 0.2.0 | Hide tool schemas nobody calls (legacy aliases by default, plus any tool you name) so they stop riding in every model request. |
| [@risaddex/dsh-plugin-worktree-root](https://github.com/risaddex/dsh-plugins) | 0.1.0-rc.1 | Replaces the host worktree service so a worktree created from inside another worktree lands as a sibling in the primary checkout's pool. `from` and the default HEAD still resolve in the calling checkout. The Forge panel's cleanup switch still targets the built-in row; set retainOnArchive on this bundle's row instead. |
| [dsh-skills-deck](https://github.com/risaddex/dsh-plugins) | 2.2.0 | Bundles Matt Pocock's engineering and productivity skills and an issue-tracker deck: maps, specs and tickets on GitHub, GitLab, local Markdown or Linear, with English as the default language. |
| [dsh-spec-anchored](https://github.com/risaddex/dsh-plugins) | 0.2.0 | The spec-anchored method as a plugin: sa-* skills, implementation protocol, agent contracts and policy, plus a progress panel that projects specs/ and .agent-runs/ (capability stage, run phase, ID coverage, terminal). |
| [@risaddex/event-relay-dsh-adapter](https://github.com/risaddex/dsh-plugins-index) | 0.2.1 | Central event relay (GitHub, Gitea, Alertmanager/Grafana and generic webhooks) with a DSH adapter: per-Mac long-poll consumer, durable local state, event cards grouped by subject, optional wake, and the fixed relay_subscribe/unsubscribe/unseen/accept/dismiss tools. |

## Add it to DeepSeek Harness

1. Open **Settings → Plugin market → Add index** (or **Plugins → Discover → Add index**).
2. Paste https://raw.githubusercontent.com/risaddex/dsh-plugins-index/main/index.json.

Install specs are git+ URLs pinned to a commit. A plugin hosted in a private
repository needs GitHub credentials available to git on the installing machine
(for example, run gh auth login first). Plugins in public repositories install
for anyone.

Generated by scripts/publish-index.mjs in the private dsh-plugins repository.
