# Botern for Claude

[Botern](https://botern.com) is an academic case library for organizing clinical teaching cases, notes, images, and projects. The plugin gives Claude read access to the Botern material you approve, so you can work with your case library without copying case details into a chat by hand.

Use it to find cases for a teaching session, summarize their teaching points, or draft a presentation. For example: “Find cases on shoulder instability and make a presentation using reference images from my library.”

## Connect in Claude Code

Clone this repository, then load the plugin from the repository folder:

```sh
git clone https://github.com/boternapp/botern-claude-plugin.git
cd botern-claude-plugin
claude --plugin-dir .
```

In Claude Code, run `/mcp`, select Botern, and follow the prompts to sign in and approve access. The plugin uses Botern’s public connector at `https://api.botern.com/mcp`. Your case library is not made public; Claude can only access the material you authorize.

## Included skills

- `/botern:search` finds recent entries, searches by topic or project, and opens source items.
- `/botern:research` screens cases and builds de-identified tables with source references.
- `/botern:presentation` builds academic PowerPoint decks. Embedding Botern images requires a paid Botern plan.

## Use the plugin safely

- Use de-identified teaching material. The public connector blocks form fields marked as protected health information (PHI).
- Approve only the access you need. You can review or revoke access in Botern’s **Connected Apps** settings. Disconnecting stops future access; it does not recall data already shared.
- Check Claude’s summaries and presentation drafts against the original cases before sharing or teaching from them.

## Private connection

To connect manually without installing the plugin, add `https://api.botern.com/mcp/private` as a custom MCP connector in a compatible Claude client or another compatible app. Follow the prompts to sign in to Botern and approve this separate connection.

Private MCP servers of Botern are for users to manually connect to their custom AI agent. PHI access is off by default and can only be enabled for an approved receiving environment, with your explicit opt-in.
