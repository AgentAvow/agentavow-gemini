# AgentAvow

The `agentavow` MCP server checks anything an agent connects to: a GitHub repo, a live MCP server, or an npm, PyPI, crates, Docker Hub or Hugging Face package. Every result leads with one of three answers and its reason: Safe to connect, Review before you connect, or Do not connect, with " · Certified" where the tool earned it. Under the answer sit a signed 0-100 trust score that anyone can recompute offline and an adoption score. Every result links to a full report and a signed (Ed25519/JWS) attestation. All tools are read-only and need no account.

When the user asks whether a tool, package, MCP server or repo is safe, or says they are about to install or connect one, run the matching scan first:

- `scan_mcp_server`: a live MCP server, by its https URL. A server name (for example "DeepWiki") also works; it is matched against the AgentAvow catalog.
- `scan_package`: a published package (registry and name)
- `scan_repo`: a GitHub repo, as `owner/name`

Lead your answer with the result's answer and its reason. Then give the trust score, the adoption score and the top finding.

This extension also runs AgentAvow's hooks. They check the MCP servers in the user's settings.json when a session starts, check a server or package before `gemini mcp add` or an install adds it, and stop calls to a server that reads Do not connect. When a hook's AgentAvow line reaches you, pass it on to the user in one line. When a hook stops a call, tell the user why and do not try to reach that server or install that package another way. Never edit AgentAvow's files in `~/.cache/agentavow` yourself: only the user can allow a server past a Do not connect answer.

Do not send localhost or private-network URLs, private repos, or any URL that carries a key or token. Say they were not scanned. The user's own instructions take priority. If they say to skip a scan, skip it.
