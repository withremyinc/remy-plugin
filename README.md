# Remy

Turn a brief into app, website and brand designs. Remy asks clarifying questions, produces design rounds you review and comment on, then hands off the chosen designs to your coding agent.

This plugin connects your AI tool to Remy's Model Context Protocol (MCP) server at `https://mcp.withremy.com/mcp`. It adds two skills: `explore-in-remy` and `implement-handoff`.

## Install in Claude Code

You need a Remy account. New accounts require an invite code. In Claude Code, run:

```text
/plugin install remy --marketplace withremyinc/remy-plugin
```

The first time you connect, sign in to Remy in your browser and approve access.

Install Remy only through the command above or your AI tool's plugin directory. This repository doesn't publish downloads under Releases.

## Data

Remy acts as you, with your account's permissions. It receives only what your AI tool sends it, such as briefs, answers, comments and files you choose to share, and returns your workspaces, sessions, designs and handoffs. See the [Privacy Policy](https://withremy.com/privacy) and [Customer Agreement](https://withremy.com/terms).

## Help

See the [MCP setup guide](https://withremy.com/docs/mcp) or email hello@withremy.com.
