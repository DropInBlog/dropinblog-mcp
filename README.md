<p align="center">
  <img src="assets/logo.png" alt="DropInBlog" width="96" height="96">
</p>

# DropInBlog MCP Server

The official [Model Context Protocol](https://modelcontextprotocol.io) server for [DropInBlog](https://dropinblog.com). It lets an AI agent write, edit, schedule and publish posts on your DropInBlog blogs, plan topics, and manage categories, authors, media, redirects and blog settings.

The server is hosted by DropInBlog. There is nothing to install or run.

| | |
| --- | --- |
| Endpoint | `https://app.dropinblog.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1: you sign in with your DropInBlog account. Clients register themselves (dynamic client registration), so no API key is needed. |
| Registry name | [`com.dropinblog/dropinblog`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.dropinblog) |

You need a DropInBlog account. The agent can do what your account can do on the blogs you have access to, and some tools depend on your blog's plan.

## Setup

### VS Code (GitHub Copilot)

Add this to `.vscode/mcp.json` in your workspace, or to your user `mcp.json`:

```json
{
  "servers": {
    "dropinblog": {
      "type": "http",
      "url": "https://app.dropinblog.com/mcp"
    }
  }
}
```

Start the server and sign in to DropInBlog when VS Code asks.

### Claude Code

```sh
claude mcp add --transport http dropinblog https://app.dropinblog.com/mcp
```

Then run `/mcp` in Claude Code and choose **Authenticate**.

### Claude (claude.ai and Claude Desktop)

Open **Settings → Connectors → Add custom connector**, enter `https://app.dropinblog.com/mcp`, and sign in to DropInBlog.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dropinblog": {
      "url": "https://app.dropinblog.com/mcp"
    }
  }
}
```

### Other clients

Any MCP client that supports Streamable HTTP and OAuth can connect to `https://app.dropinblog.com/mcp`.

## Getting started

Ask your agent to list your blogs. It calls `get_current_identity`, then `set_active_blog` to choose the blog to work on. Most tools act on the active blog.

Some things to try:

- "Draft a post about spring gardening tips and schedule it for next Monday at 9am."
- "Check the SEO of my latest post and fix what you can."
- "Move every post in the News category to Announcements."
- "Set up a redirect from /old-pricing to /pricing."

## Tools

| Area | Tools |
| --- | --- |
| Account and blogs | `get_current_identity`, `list_blogs`, `set_active_blog` |
| Posts | `create_post`, `update_post`, `get_post`, `search_posts`, `duplicate_post`, `trash_post`, `restore_post`, `publish_post`, `schedule_post`, `unpublish_post` |
| Revisions | `list_post_revisions`, `get_post_revision`, `update_post_revision`, `restore_post_revision` |
| SEO and content | `get_seo_analysis`, `get_content_guidelines`, `manage_post_faqs`, `suggest_related_posts`, `set_related_posts`, `get_post_analytics` |
| BlogPilot (topic planning and drafts) | `get_blog_pilot_overview`, `start_blog_pilot_setup`, `list_blog_pilot_topics`, `get_blog_pilot_topic`, `generate_blog_pilot_titles`, `generate_blog_pilot_outlines`, `create_blog_pilot_draft`, `list_blog_pilot_drafts`, `get_blog_pilot_draft_instructions` |
| Categories | `list_categories`, `create_category`, `update_category`, `trash_category`, `restore_category`, `reorder_categories` |
| Authors | `list_authors`, `create_author`, `update_author`, `trash_author`, `restore_author` |
| Snippets | `create_snippet`, `update_snippet`, `list_snippets`, `get_snippet` |
| Media | `list_media`, `get_media_usage`, `import_media_from_url`, `rename_media_file`, `delete_media_file`, `create_media_folder`, `rename_media_folder`, `delete_media_folder` |
| Design and settings | `get_blog_settings`, `update_blog_settings`, `update_design_settings`, `get_custom_css`, `update_custom_css`, `manage_paragraph_styles` |
| Redirects | `list_redirects`, `create_redirect`, `update_redirect`, `delete_redirect` |
| Team | `list_team_members`, `invite_team_member`, `resend_invitation`, `revoke_invitation`, `update_team_member`, `remove_team_member`, `list_audit_logs` |
| Support | `contact_support`, `list_support_conversations`, `reply_to_support` |

Plans and billing are handled in the DropInBlog admin, not through the server.

## About this repository

The server itself runs in DropInBlog's application. This repository holds its public documentation and the [`server.json`](server.json) published to the [MCP Registry](https://registry.modelcontextprotocol.io).

## Support and privacy

- Help: [dropinblog.com/contact](https://dropinblog.com/contact/)
- Privacy policy: [dropinblog.com/privacy](https://dropinblog.com/privacy/)
- Terms of service: [dropinblog.com/tos](https://dropinblog.com/tos/)
