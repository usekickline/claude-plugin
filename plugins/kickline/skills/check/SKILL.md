---
name: check
description: Check the user's Kickline posts - what is scheduled, what published, what failed and why, and the credits left. Use when the user asks about their Kickline calendar, a failed post, or their credits.
---

# Check Kickline posts

Kickline's MCP tools (server `kickline`) do the work. If they are not connected, tell the user to run `/mcp`, pick
`kickline` and sign in to Kickline, then try again. At sign-in they choose which workspaces Claude may use.

1. **Workspaces.** If `list_workspaces` exists, the user connected several workspaces: call it first, and pass the
   right `workspaceId` to every other tool. When the user did not say which workspace, ask. Never mix files, accounts or
   posts between workspaces. For a question about all of them, check each in turn.
2. `get_workspace` for the plan, the posts made this month and the credits left.
3. `list_posts` with `status: "scheduled"` for what goes out next, in time order.
4. `list_posts` with `status: "failed"`. For each, say the network and why it failed in plain words (for example
   "the account needs reconnecting in Kickline"). Offer to schedule it again; that needs the user's yes.

Lead with failures, then what is coming up, then credits. Keep it short.
