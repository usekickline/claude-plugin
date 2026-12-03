---
name: check
description: Check the user's Kickline posts - what is scheduled, what published, what failed and why, and the credits left. Use when the user asks about their Kickline calendar, a failed post, or their credits.
---

# Check Kickline posts

Kickline's MCP tools (server `kickline`) do the work. If they fail with a missing or wrong API key, tell the user to
make a key in Kickline under **Workspace › API** and enter it in this plugin's settings (`/plugin`, then Kickline).

1. `get_workspace` for the plan, the posts made this month and the credits left.
2. `list_posts` with `status: "scheduled"` for what goes out next, in time order.
3. `list_posts` with `status: "failed"`. For each, say the network and why it failed in plain words (for example
   "the account needs reconnecting in Kickline"). Offer to schedule it again; that needs the user's yes.

Lead with failures, then what is coming up, then credits. Keep it short.
