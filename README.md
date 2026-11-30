# Core Wrk Plugins

Public plugin manifests, conversational skills, and MCP Registry metadata for **Core Wrk Assessments** (`https://mcp.corewrk.com/mcp`).

## Packages

- `plugins/core-wrk-assessments-openai/`: Portable OpenAI plugin manifest (`plugin.json`), remote MCP config (`mcp.json`), icon asset, and SMB AI Readiness skill.
- `plugins/core-wrk-assessments-claude/`: Anthropic plugin bundle (`.claude-plugin/plugin.json`, `.mcp.json`, skill, README, and MIT license).
- `registry/server.json`: Official MCP Registry metadata for `com.corewrk/assessments` (`1.0.0`).

## Remote MCP Service

- **Endpoint:** `https://mcp.corewrk.com/mcp`
- **Transport:** Stateless Streamable HTTP (`noauth`, `readOnlyHint: true`)
- **Privacy:** Contact-free by design. No login, no email gate, and no storage of assessment inputs or transcripts.
- **Privacy Policy:** https://corewrk.com/privacy
- **Terms of Service:** https://corewrk.com/terms

## License

The public plugin manifests and skills in this repository are licensed under the [MIT License](LICENSE). The hosted assessment backend remains proprietary to Core Wrk, LLC.
