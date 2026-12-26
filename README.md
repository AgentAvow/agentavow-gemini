# AgentAvow for Gemini CLI

Checks your MCP servers and packages before Gemini uses them. Each check answers Safe to connect, Review before you connect, or Do not connect, with the reason. Under the answer you get two scores, a signed 0-100 trust score anyone can verify offline and an adoption score, and the findings behind them.

## Install

    gemini extensions install https://github.com/AgentAvow/agentavow-gemini

Gemini CLI shows what the extension adds (its hooks, the MCP server and `GEMINI.md`) and asks you to confirm. It asks again when an update changes any of them. Start a new session afterwards.

To update, run this in a terminal, confirm, and start a new session:

    gemini extensions update agentavow

Gemini CLI updates an extension by itself only when you installed it with `--auto-update`.

**If you used 0.2.0** and a server in your Gemini settings was started from a package address with a token or login in it, such as `npx git+https://TOKEN@github.com/you/server`, change that token: 0.2.0 could send it to agentavow.com. More in the [security notice](https://github.com/AgentAvow/AgentAvow/security/advisories/GHSA-gcph-vg44-fwf8).

## What it checks by itself

The extension runs AgentAvow's hooks, the same scripts as the AgentAvow plugin for Claude Code, Codex and Grok Build. Use a current Gemini CLI: hooks shipped in early 2026, and a hook's "ask" answer (used below) arrived in March 2026 (google-gemini/gemini-cli#21146).

- **When a session starts**, it checks the MCP servers in `~/.gemini/settings.json`, the project's `.gemini/settings.json`, Gemini's system settings and your other extensions that are enabled for the folder, plus the project's direct dependencies (`package.json`, `requirements.txt`, `pyproject.toml`, `Cargo.toml`). You see one line, for example "AgentAvow pre-check: checked 3 MCP servers…". A server it already checked isn't sent again until its answer is due for a refresh.
- **Before a server or package is added**, it checks a `gemini mcp add` (or `claude mcp add`), a write to `.gemini/settings.json` or `.mcp.json`, and a package installed by name with npm, pnpm, yarn, bun, pip, uv, pipx or poetry. Do not connect asks you before it goes ahead. Review before you connect is a one-line note. Safe to connect stays silent. A `gemini mcp add` it can't read as one server asks too. `gemini extensions install` isn't checked when it runs: the new extension's servers are checked at your next session start.
- **Before every MCP tool call**, it stops calls to a server that reads Do not connect and tells Gemini why. It asks you first when a tool's definition has changed since the server was checked, and before a call to a server that has no answer yet, until the answer is in.

To use a Do not connect server anyway, add the one line AgentAvow shows you (with a confirmation code only you see) to `~/.cache/agentavow/allowed-servers.txt`. A line from extension 0.2.0 stops working once: the next refusal shows the one to replace it with. To switch the per-call check off, run `/hooks disable agentavow-gate`, and `/hooks enable agentavow-gate` to turn it back on. `/hooks panel` lists all three hooks: `agentavow-precheck`, `agentavow-gate` and `agentavow-pre-install`.

Asking needs an interactive session. Every hook is fail-open: offline, a timeout or anything unexpected means silence, and your session and tool calls go on as if the hook weren't installed. The hooks need `sh` and Python 3.9 or newer ([where they look for it](https://github.com/AgentAvow/AgentAvow/tree/main/plugins/agentavow-trust#python-for-the-hooks)). On Windows that means Git for Windows' `sh`. Without Python the checks are off, and a line says so.

## On request

The extension also adds the AgentAvow connector, so you can ask whether a tool is safe before you connect it, for example "Is the npm package left-pad safe?" or "Should I add the DeepWiki MCP server?"

- The remote MCP server `https://agentavow.com/mcp` (streamable HTTP; read-only tools; no account or key). Requests carry the User-Agent `gemini-cli-agentavow/<version>`, so AgentAvow can tell they come from Gemini CLI.
- Tools: `scan_repo`, `scan_package`, `scan_mcp_server`, `verify_trust`, `check_interaction_safety`, `lookup_identity`, `get_trust_badge`, `about_agentavow`
- A short `GEMINI.md` telling Gemini when to scan and how to read a result

## What leaves your machine

- The URL of each MCP server checked, without its login, query and `#` part, or the registry name and version of each package. Localhost, private-network URLs, `.local` / `.internal` names and URLs that look like they carry a secret are never sent. Neither is a package that comes from an address or a folder instead of a public registry. A short key in a server's address, or a short password after an option, can't always be told from an ordinary name, so keep keys in env settings or headers.
- A random install ID, made once per machine, used only to count active installs. Once a day it also goes out with the script version and app type. `AGENTAVOW_ANON_ID=off`, set in the environment Gemini CLI starts from, turns both off.
- To compare a server's tool definitions with the signed ones, the per-call check lists that server's tools. Those requests go to the server itself, never to AgentAvow.

Results are kept in `~/.cache/agentavow/`, the same folder the AgentAvow plugin uses.

## About the scripts

`scripts/` holds copies of the hook scripts from the AgentAvow plugin ([plugins/agentavow-trust/scripts](https://github.com/AgentAvow/AgentAvow/tree/main/plugins/agentavow-trust/scripts), version 0.1.91). The Python files are unchanged, and `run_hook.sh` also keeps Python's own warnings quiet, because Gemini CLI would show them. Don't edit them in this repo.

## Links

- Reports and offline verification: https://agentavow.com
- Connector docs: https://agentavow.com/docs/mcp-connector
- Privacy: https://agentavow.com/legal/privacy
- Issues: https://github.com/AgentAvow/AgentAvow/issues

MIT licensed. Also on npm and PyPI as `agentavow-trust`, and as a plugin for Claude Code, Codex and Grok Build.
