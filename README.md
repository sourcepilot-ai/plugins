# SourcePilot plugins

Plugins that connect coding agents to [SourcePilot](https://sourcepilot.ai).

## SourcePilot for Claude Code

Connects Claude Code to one SourcePilot project: read its specification,
build what it says, and propose changes back.

```
/plugin marketplace add sourcepilot-ai/plugins
/plugin install sourcepilot@sourcepilot
```

Then run `/mcp` and sign in. See [plugins/sourcepilot](plugins/sourcepilot/README.md)
for sign-in, use in CI, and privacy.
