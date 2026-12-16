# Buzzy for Claude Code

Buzzy is the AI growth partner for Buzzable hosts: create and grow communities and events, write posts and price
tickets, with every outward action approved by the host. This repo is a Claude Code plugin marketplace with one
plugin, `buzzy`.

## Install

In Claude Code:

```
/plugin marketplace add Mool-AI-Inc/buzzy-plugin
/plugin install buzzy@buzzy
```

Restart Claude Code, then type `/mcp`, choose **buzzy** and **Authenticate**. A browser window opens Buzzy's sign-in:
sign in with your Buzzable account and approve access. Then ask, for example: "Using Buzzy, show me my upcoming events
and how ticket sales are going."

## Update

```
/plugin marketplace update buzzy
```

## What's inside

- `plugins/buzzy/skills/`: the `buzzy` skill (routing, scope, consent and safety rules) and the task skills:
  create and edit communities and events, create posts, optimize ticket pricing, grow a community, grow event
  attendance.
- `plugins/buzzy/.mcp.json`: the Buzzy server, `https://buzzy-uat.moolai.ai/mcp` (UAT). Set `BUZZY_GATEWAY_URL` to
  use another deployment.

Buzzy only acts on the signed-in host's own communities and events. Anything that reaches people, publishes or changes
prices is prepared as a plan and needs the host's approval on Buzzy's approval page.
