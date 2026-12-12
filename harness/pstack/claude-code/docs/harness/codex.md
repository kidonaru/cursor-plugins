# pstack in Codex

Use these mappings for Cursor terms in pstack. Resolve `<pstack>` from the installed skill's path. It is the directory containing both `skills/` and `docs/`. Follow the current session's tool schemas and permissions when running the workflow.

## Tools

| Cursor | Codex |
| --- | --- |
| `Task`, `generalPurpose` | Use `spawn_agent` when delegation is available and authorized. Use the default agent type. If delegation is unavailable, do the work in the current session and verify it separately. |
| `AskQuestion` | Use `request_user_input` when exposed by the current session. Ask in chat when user input is required and the tool is unavailable. |
| Open a todolist | Use `update_plan` when available. Keep the next steps in the conversation otherwise. |
| Run another pstack skill | Read `<pstack>/skills/<name>/SKILL.md` and follow it. Users can select the installed skill with the `$` picker, such as the `poteto-mode` skill from pstack. |
| `Read`, `Grep`, `Glob` | Use the available workspace tools or shell. Use `rg` and `rg --files` when available. |

## Subagents and models

Use `gpt-6.3-astra` (GPT-6.3 Astra) for pstack subagents in Codex. Use `low` for mechanical edits, straightforward checks, and other routine tasks. Use `medium` for implementation, debugging, design, and reviews that require judgment.

Apply this policy before any pstack playbook's Cursor model, budget, or fallback instructions. Pass the model and reasoning effort explicitly when the Codex delegation tool exposes those fields. If the tool can only inherit settings, delegate only when the inherited settings match the requested model and effort. Otherwise complete the work in the current session and mention why delegation was unavailable.

| Cursor | Codex |
| --- | --- |
| `poteto-agent`, `comment-sicko` | Give the default agent the relevant instructions from `<pstack>/agents/<name>.md` in its brief. Use the Markdown body as instructions. |
| `readonly: true` | Give the agent an inspection-only brief and check its result. For `readonly: false`, assign the files it may edit. |
| `environment: "cloud"`, `cloud_base_branch` | When isolation is needed and allowed, prepare a local Git worktree from the named base and give its path to the agent. |
| `run_in_background: true` | Spawn the agent, continue independent work, and wait for its result when the next step depends on it. |
| `resume` | Follow up with the existing agent if the tool supports it. Otherwise pass the prior result and workspace path to a new agent. |
| `file_attachments` | Give the agent paths it can read. |
| Cursor model slugs such as `claude-`, `grok-`, and `gpt-`; `auto` and `inherit-parent` | Apply the Codex subagent policy above. Report shared model usage when a panel calls for different vendors. |
| `pstack-models.mdc` and `setup-pstack` | The Codex subagent defaults are defined above. Start with the `poteto-mode` skill and skip the Cursor role file and setup questionnaire. |

## Paths and integrations

| Cursor | Codex |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | Use `.agents/skills/` for project skills and `~/.agents/skills/` for user skills. |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | Use the installed pstack path and the Codex plugin manifest. |
| `.cursor/rules/`, always-applied rule | Use the project's `AGENTS.md` for project instructions. |
| Upstream pstack URLs | Read the bundled file under `<pstack>` when present. |
| `agent-transcripts` | Use the current session history or logs available through the host. Skip transcript analysis when they are unavailable. |
| Cursor-only features | Use the forge CLI or an available integration for ordinary PR work. Treat existing Bugbot comments as review threads. Skip steps requiring Cursor Automations, Bugbot controls, Cursor cloud agents, or other unavailable integrations, mention the skipped step, and continue with the applicable workflow. |
