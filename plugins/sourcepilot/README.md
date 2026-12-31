# SourcePilot for Claude Code

Connects Claude Code to one SourcePilot project, so it can read the project's
specification (requirements, parts, interfaces, verifications), build what it
says, and propose changes back.

What it adds:

- the **SourcePilot MCP server** (`sourcepilot`), six tools: `project`,
  `skill_guide`, `tool_definitions`, `changes_since`, `call`, `batch_call`;
- the skill **`/sourcepilot:work-from-a-sourcepilot-spec`**: how to read a
  specification, what "done" means, and how to report back.

## Install

In Claude Code:

```
/plugin marketplace add sourcepilot-ai/plugins
/plugin install sourcepilot@sourcepilot
```

To try it from a checkout without installing:

```
claude --plugin-dir ./plugins/sourcepilot
```

## Sign in

Run `/mcp`, choose the SourcePilot server (listed as
`plugin:sourcepilot:sourcepilot`), and sign in. Your browser opens
SourcePilot; you choose the ONE project this agent may work in and allow it.
From a shell, `claude mcp login plugin:sourcepilot:sourcepilot` does the same.

- The agent acts as you, in that project only.
- What it writes goes into a draft of yours that becomes a proposal. Nothing
  reaches the project until you accept it in SourcePilot.
- A connection that goes unused for a day lapses; the agent asks you to sign
  in again. You can see and disconnect connected agents in SourcePilot under
  Settings, Outside agents.

## Without a browser (CI, scripts)

Make an access token in SourcePilot (Settings, Outside agents); it is tied
to one project. Then add the server yourself instead of using the plugin's
entry, sending the token as a header:

```
claude mcp add --transport http sourcepilot-token https://api.sourcepilot.ai/mcp \
  --header "Authorization: Bearer $SOURCEPILOT_TOKEN"
```

Keep the token out of files you commit.

## Another server address

The plugin points at `https://api.sourcepilot.ai/mcp`. To use another
SourcePilot (a local one, for example), set `SOURCEPILOT_MCP_URL` before
starting Claude Code:

```
SOURCEPILOT_MCP_URL=http://localhost:8000/mcp claude
```

## Privacy

The plugin sends nothing anywhere by itself. The agent's tool calls go to
your SourcePilot server, as you, under SourcePilot's
[Privacy Policy](https://www.sourcepilot.ai/privacypolicy).
