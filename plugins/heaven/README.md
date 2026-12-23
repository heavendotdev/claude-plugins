# Heaven Sandboxes

[Heaven](https://heaven.dev) gives each coding agent an isolated Linux VM.
Run a test suite, disconnect and come back for the result. Save files in
`/work` for a fresh boot, or pause a standard sandbox to resume its processes.
Nested sandboxes support file saves only.

The skill helps the agent check the selected project's sandboxes, follow
queued work and confirm a save. Closing the conversation leaves a running
sandbox active until you stop it, its end time comes or it pauses because
nothing uses it.

## Install

In Claude Code:

```
/plugin marketplace add heavendotdev/claude-plugins
/plugin install heaven@heaven
```

Use `/mcp` to sign in through the browser and choose a project.
The plugin connects to `https://heaven.dev/mcp`.

Choose your project in the browser as a member or owner. **Full access** is
selected, so the agent can run commands, change files, create, copy and
delete sandboxes, save snapshots and open private previews. Running
sandboxes use project credit. Choose **Read-only** to let it only look. To
change your choice later, reconnect. If Claude asks you to reconnect after
updating, use `/mcp` and choose the same project and access level. A
connection approved before copies and previews needs that for them.

## Try

- Which sandboxes in my project are running?
- Create a sandbox and check its Linux version.
- Stop that sandbox and keep the files. You can end its running processes.
- Copy that stopped sandbox, then serve the app on port 3000 and show it to me.

## Links

- Docs: https://heaven.dev/docs/mcp
- Support: https://heaven.dev/docs/support, support@heaven.dev
- Privacy: https://heaven.dev/privacy
- Terms: https://heaven.dev/terms
