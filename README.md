# Kickline

Kickline makes short social posts for your brand, such as slideshows, short videos and text posts, from formats that
are working on TikTok and Instagram right now, and schedules them to your connected social accounts. This plugin brings
it into Claude Code, so you can fill a week of posts from the place you already work.

## What it adds

- **The Kickline MCP server** (`https://usekickline.com/api/mcp`): your workspaces, connected accounts, post ideas,
  posts, making a post, uploading your own videos and pictures, posting now, scheduling and cancelling.
- **`/kickline:make`**: picks ideas that fit your request, makes the posts and shows them. Making a post costs credits,
  so it asks first; nothing is published until you say so.
- **`/kickline:post`**: uploads your own video or pictures and posts them to the networks you pick, now or later. It
  asks before anything goes out.
- **`/kickline:check`**: what is scheduled, what failed and why, and the credits you have left.

## Setup

1. Install the plugin, then run `/mcp`, pick `kickline` and sign in to Kickline in your browser.
2. Tick the workspaces Claude may use. You can connect several; Claude asks which one when it is not clear.
3. Remove access any time in Kickline under **Workspace › API**.

## Support

Email: support@usekickline.com

## Install

```
/plugin marketplace add usekickline/claude-plugin
/plugin install kickline@kickline
```

Or from our own server: `/plugin marketplace add https://usekickline.com/claude-plugin.git`.
