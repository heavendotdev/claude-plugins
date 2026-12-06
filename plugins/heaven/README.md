# Heaven

Heaven (heaven.dev) gives you persistent Linux virtual machines, called
Computers, with root access. Ask Claude to create a Computer, run commands
in it, move files in and out, publish its website, take and restore
snapshots, and share it with people.

A Computer keeps its disk and keeps running after the conversation ends.
Computers in a pool share their CPU, memory and storage, and a Computer's
website is private until you open it to others.

Heaven is for developers and teams who want a real Linux machine for
agents, builds, services and experiments. The plugin uses the capacity your
Heaven account already has. A command run from the plugin can take up to 30
seconds and returns up to 1 MiB of output; for longer work, start it in the
background and check on it.

## What it does

- Create, start, stop and delete Linux Computers
- Run commands and move files in a Computer
- Publish a Computer's website
- Take and restore snapshots
- Share Computers with people

## Install

In Claude Code:

```
/plugin marketplace add heavendotdev/claude-plugins
/plugin install heaven@heaven
```

The plugin connects to Heaven's hosted MCP server, `https://heaven.dev/mcp`.
The first time a Heaven tool is used, run `/mcp` and sign in to heaven.dev
in the browser.

## Try

- List my Heaven Computers and which are running
- Create a Computer called scratch and show its Linux version
- Take a snapshot of my Computer before I change it

## Links

- Docs: https://heaven.dev/docs/mcp
- Support: https://heaven.dev/docs/support, support@heaven.dev
- Privacy: https://heaven.dev/privacy
- Terms: https://heaven.dev/terms
