# Heaven's Claude plugins

The plugin marketplace of Heaven (heaven.dev), which gives you persistent
Linux virtual machines, called Computers, with root access.

| Plugin | What it does |
| --- | --- |
| [heaven](plugins/heaven) | Create and manage Heaven Computers from Claude: run commands, move files, publish websites, share Computers and take snapshots, through Heaven's hosted MCP server. |

## Install

In Claude Code:

```
/plugin marketplace add heavendotdev/claude-plugins
/plugin install heaven@heaven
```

Or from a shell:

```sh
claude plugin marketplace add heavendotdev/claude-plugins
claude plugin install heaven@heaven
```

Then run `/mcp` in Claude Code and sign in to heaven.dev.

Docs: https://heaven.dev/docs/mcp. Support: support@heaven.dev.
