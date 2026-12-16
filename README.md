# Botern for Claude

This package connects Claude to Botern's public MCP endpoint, `https://api.botern.com/mcp`. It uses the same restricted policy as Botern's ChatGPT directory app. Do not use it to share identifiable patient information.

## Test in Claude Code

From the backend repository root:

```sh
claude plugin validate ./botern-claude-plugin
claude --plugin-dir ./botern-claude-plugin
```

In Claude Code, use `/mcp` to start OAuth, sign in to Botern, and approve the connection. For release testing, use the directory client's approved OAuth identity. The public endpoint preserves Botern's existing client approval requirements: for a Claude CIMD client, the Botern operator must configure its exact metadata URL in both `MCP_OAUTH_METADATA_CLIENTS` and `MCP_CLINICAL_CLIENTS`. If the distribution uses an existing registered client instead, use that client ID and its registered callback; don't put a secret in the plugin. Confirm the directory's actual OAuth identity and callback before submitting.

## Manual connection

For a compatible Claude, ChatGPT, or other MCP client, add `https://api.botern.com/mcp/private` as a custom remote MCP server and follow the Botern OAuth prompt. A client that supports CIMD and sends the private resource indicator needs no manually entered client ID or secret. This is separate from the plugin. Private connections do not grant PHI access by default.
