# Kickline

Kickline makes short social posts for your brand, such as slideshows, short videos and text posts, from formats that
are working on TikTok and Instagram right now, and schedules them to your connected social accounts. This plugin brings
it into Claude Code, so you can fill a week of posts from the place you already work.

## What it adds

- **The Kickline MCP server** (`https://usekickline.com/api/mcp`): your workspace, connected accounts, post ideas,
  posts, making a post, scheduling and cancelling.
- **`/kickline:make`**: picks ideas that fit your request, makes the posts and shows them. Making a post costs credits,
  so it asks first; nothing is published until you say so.
- **`/kickline:check`**: what is scheduled, what failed and why, and the credits you have left.

## Setup

1. Install the plugin. Claude Code asks for your **Kickline API key**: make one in Kickline under **Workspace › API**.
2. The key is kept in your system's secure credential store and sent only to usekickline.com.

## Support

Email: support@usekickline.com

## Install

```
/plugin marketplace add usekickline/claude-plugin
/plugin install kickline@kickline
```

Or from our own server: `/plugin marketplace add https://usekickline.com/claude-plugin.git`.
