# Botern for Claude

Connect Claude to your Botern case library through `https://api.botern.com/mcp`. Do not use this connection to share identifiable patient information.

## Connect in Claude Code

From the folder containing this README, run:

```sh
claude --plugin-dir .
```

In Claude Code, run `/mcp`, select Botern, and follow the prompts to sign in and approve access.

## Manual connection

If you’re connecting manually instead of using the plugin, add `https://api.botern.com/mcp/private` as a custom connector in a compatible client. Then sign in to Botern and approve access. Private connections do not grant access to protected health information by default.
