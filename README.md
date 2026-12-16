# DropInBlog MCP Server

The official [Model Context Protocol](https://modelcontextprotocol.io) server for [DropInBlog](https://dropinblog.com). It lets an AI agent write, edit and publish posts on your DropInBlog blogs, plan topics with Blog Pilot, raise each post's SEO score, and check how your site is doing in Google Analytics and Google Search Console. It can also manage categories, authors, your team, media, Smart Snippets™, styling, settings and redirects. Built-in skills walk the agent through bigger jobs, such as writing a post from start to finish, so the results sound like your blog.

The server is hosted by DropInBlog, so there's nothing to install and no API key: you sign in with your DropInBlog account.

## Setup

### VS Code (GitHub Copilot)

Click **Install MCP server** on [our GitHub MCP Registry page](https://github.com/mcp/com.dropinblog/dropinblog), or add `https://app.dropinblog.com/mcp` as an HTTP server.

### Claude

Open the [DropInBlog plugin in Claude's directory](https://claude.ai/directory/dropinblog), connect it, and sign in to DropInBlog when asked.

### ChatGPT

Open the [DropInBlog plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0dd6c7f7f88191a410a8a745c9dd88), connect it, and sign in to DropInBlog when asked.

### Perplexity

Open the [DropInBlog plugin for Perplexity](https://www.perplexity.ai/plugins/connectors/dropinblog), connect it, and sign in to DropInBlog when asked.

### Other clients

Any MCP client that supports Streamable HTTP and OAuth can connect to `https://app.dropinblog.com/mcp`.

## Getting started

The agent starts on the blog you last had open in DropInBlog. To work on another, ask it to switch blogs.

It can only do what your role on the blog allows, the same as in the DropInBlog editor. For example, posts published by a Writer are saved as private.

Some things to try:

- "Draft a post about spring gardening tips and schedule it for next Monday at 9am."
- "Check the SEO of my latest post and fix what you can."
- "Which searches brought readers to my blog last month, and which posts lost clicks?"
- "Add FAQs to my latest post."

Full reference: [dev.dropinblog.com/reference/mcp-server](https://dev.dropinblog.com/reference/mcp-server)

## Skills

Skills are step-by-step instructions the server gives your agent. They say which tools to use in which order, what to check with you before saving, and how to keep a post sounding like your blog. Clients that support MCP skills pick the right one when you ask; other clients still have every tool below.

| Skill | What it does |
| --- | --- |
| `writing-blog-posts` | Writes, rewrites or improves a post to match your blog's style, with images and a good SEO score. New posts stay drafts until you publish them. |
| `drafting-blog-pilot-posts` | Takes a Blog Pilot topic through titles and an outline to a fully written draft, tracking each stage as it goes. |
| `adding-post-faqs` | Writes FAQs from a post's content and asks before adding them to a published post. |
| `removing-ai-writing-patterns` | Edits a post so it reads like your blog's writer instead of an AI, without changing its facts, keywords or headings. |
| `styling-blogs` | Changes how your blog looks, choosing between Settings, Design settings, paragraph styles and Custom CSS. |

## Tools

### Account and blogs

| Tool | What it does |
| --- | --- |
| `get_current_identity` | Shows who you're signed in as and which blogs you can access. |
| `list_blogs` | Lists all the blogs you can manage. |
| `set_active_blog` | Chooses which blog to work on. |

### Blog setup

| Tool | What it does |
| --- | --- |
| `get_integration_guide` | Shows how to add the blog to your website for its platform (WordPress plugin, framework package, AI site builder prompt or embed code), with the code to paste. |
| `set_blog_platform` | Saves what your website is built on and returns the setup guide for it. |
| `check_blog_integration` | Loads your blog page and checks that the blog shows on your website. |

### Posts

| Tool | What it does |
| --- | --- |
| `create_post` | Writes a new post. Save it as a draft, publish it, or schedule it for later, and set its author, categories and other sidebar settings. |
| `update_post` | Edits an existing post's content, title, status, author, categories, SEO settings, table of contents and more. |
| `get_post` | Looks up a post by ID or slug, with its content, settings, related posts, and a preview link for a draft. |
| `search_posts` | Finds posts by title, URL or keyword, status, author, category, FAQs, table of contents, call to action, pin, or date. Can sort by SEO score and look in the trash. |
| `publish_post` | Publishes a post now, or with a past date. The agent checks with you first. |
| `schedule_post` | Schedules a post to go live at a future date, or moves it to a new one. |
| `unpublish_post` | Turns a published or scheduled post back into a draft. The agent checks with you first. |
| `duplicate_post` | Copies a post into a new draft you can rework and publish. |
| `trash_post` | Moves a post to the trash. The agent checks with you first for a published post. |
| `restore_post` | Brings a post back from the trash with the status it had. |
| `get_seo_analysis` | Scores a post with the editor's 0-100 SEO analyzer and lists what to fix. Can also try a new title, description or keyword without saving. |
| `manage_post_faqs` | Adds, edits or replaces the FAQ section on a post. |
| `suggest_related_posts` | Finds the published posts closest in content to a post, with how closely each one matches. |
| `set_related_posts` | Sets the related posts shown below a post, like Manage Related in the editor. |
| `get_post_analytics` | Shows Google Analytics stats such as views, users and engagement for your posts over a date range. Needs Google Analytics connected. |

### Version history

| Tool | What it does |
| --- | --- |
| `list_post_revisions` | Lists a post's versions with when, who and what changed. |
| `get_post_revision` | Shows what one version changed, or the whole post as it was then. |
| `update_post_revision` | Pins a version so it's always kept, or gives it a label your team can recognize. |
| `restore_post_revision` | Brings a post back to an earlier version, or just one field of it. The current version stays in the history. |

### Google Analytics

Read-only reports from the Google Analytics property connected to the blog under **Integrations > Google** in DropInBlog.

| Tool | What it does |
| --- | --- |
| `ga_run_report` | Runs any Google Analytics report on your site, such as traffic sources, landing pages, countries or devices. |
| `ga_run_realtime_report` | Shows who is on your site right now. |
| `ga_run_funnel_report` | Shows how many visitors go through each step you define, and where they drop off. |
| `ga_run_conversions_report` | Reports on your key events, such as sign-ups or purchases, by channel, source, campaign, country or device. |
| `ga_get_custom_dimensions_and_metrics` | Lists the property's custom dimensions and metrics. |
| `ga_list_key_events` | Lists the key events (conversions) your property tracks. |
| `ga_get_property_details` | Shows details of the connected property, such as its name, timezone and currency. |
| `ga_list_property_annotations` | Lists the notes your team added to the property's reports. |
| `ga_list_google_ads_links` | Lists the Google Ads accounts linked to the property. |

### Google Search Console

Read-only data from the Search Console site connected to the blog under **Integrations > Google** in DropInBlog.

| Tool | What it does |
| --- | --- |
| `gsc_get_performance_overview` | Shows total clicks, impressions, click-through rate and average position, with a day-by-day trend. |
| `gsc_get_search_analytics` | Lists your top search queries, pages, countries or devices with their clicks, impressions, click-through rate and position. |
| `gsc_get_advanced_search_analytics` | Runs a detailed search report with filters (such as pages containing /blog/), sorting and more rows. |
| `gsc_compare_search_periods` | Compares two date ranges to show which queries or pages gained or lost traffic. |
| `gsc_get_search_by_page_query` | Shows the search queries that bring visitors to one page, such as a post. |
| `gsc_inspect_url_enhanced` | Checks whether Google has indexed a page, when it last crawled it, which canonical it chose, and its rich results. |
| `gsc_batch_url_inspection` | Inspects up to 10 pages at once. |
| `gsc_check_indexing_issues` | Checks up to 10 pages for indexing problems, such as pages not indexed, blocked by robots.txt, or with a different canonical. |
| `gsc_get_sitemaps` | Lists the sitemaps submitted for your site with their status. |
| `gsc_list_sitemaps_enhanced` | Lists submitted sitemaps, or the ones in a sitemap index, with errors, warnings and URL counts. |
| `gsc_get_sitemap_details` | Shows one sitemap's status, when Google last read it, its errors and warnings, and how many URLs it has. |
| `gsc_get_site_details` | Shows the connected site's details, such as your permission level and how it's verified. |

### Media

| Tool | What it does |
| --- | --- |
| `list_media` | Lists the files in a folder of your media library, or searches all of it by file name. |
| `get_media_usage` | Lists the posts that use a file, in their content or as their featured image. |
| `import_media_from_url` | Copies an image from a public URL into your media library, with a descriptive file name. |
| `rename_media_file` | Renames a file and updates every post that uses it. |
| `delete_media_file` | Permanently deletes a file and removes it from the posts that use it. The agent checks with you first. |
| `create_media_folder` | Creates an empty folder to organize files in. |
| `rename_media_folder` | Renames a folder and updates every post that uses its files. |
| `delete_media_folder` | Permanently deletes a folder with all its files. The agent checks with you first. |

### Categories

| Tool | What it does |
| --- | --- |
| `list_categories` | Lists the blog's categories in menu order, with their settings and post counts, or the ones in the trash. |
| `create_category` | Creates a category with its title, URL, SEO title and description, heading text, header image and visibility. |
| `update_category` | Changes a category's settings. Renaming keeps its URL unless you ask for a new one. |
| `reorder_categories` | Sets the order of the blog's category menu. |
| `trash_category` | Moves a category to the trash. Its posts stay, without this category. |
| `restore_category` | Brings a category back from the trash, and can put it back on the posts it was taken off. |

### Authors

| Tool | What it does |
| --- | --- |
| `list_authors` | Lists the blog's authors with their profiles and post counts, or the ones in the trash. |
| `create_author` | Creates an author with their name, role, bio, expertise, links, social profiles, SEO title and description, and photo. |
| `update_author` | Changes an author's profile. Renaming keeps their author page URL unless you ask for a new one. |
| `trash_author` | Moves an author to the trash. Their posts move to another author you choose or are left with no author. |
| `restore_author` | Brings an author back from the trash, and can put them back on the posts left with no author. |

### Team

| Tool | What it does |
| --- | --- |
| `list_team_members` | Lists the blog's owner, team members and pending invitations, with each person's role and your plan's seats. |
| `invite_team_member` | Emails someone an invitation to join the blog with the role you choose. |
| `resend_invitation` | Sends a pending invitation's email again. |
| `revoke_invitation` | Cancels a pending invitation so its link no longer works. |
| `update_team_member` | Changes a team member's role, permissions or authors, or locks them out of the blog. |
| `remove_team_member` | Removes someone from the blog. Their DropInBlog account and the posts they wrote stay. |

### Audit Log

| Tool | What it does |
| --- | --- |
| `list_audit_logs` | Lists the blog's Audit Log, newest first, with who made each change, when, and where it came from. |

### Blog styling

| Tool | What it does |
| --- | --- |
| `get_custom_css` | Shows the blog's Custom CSS, the Design settings in effect, and the parts of the layout that can be styled. |
| `update_custom_css` | Adds to or replaces the blog's Custom CSS, and flags rules that match nothing or would also style the rest of your site. |
| `update_design_settings` | Changes the Design settings: fonts, font size, link and button colors, featured image shape, image frame, and grid posts per row. |
| `manage_paragraph_styles` | Creates, changes or removes the blog's own paragraph styles, such as a callout in your brand colors. |
| `get_content_guidelines` | Lists the styles posts can use, such as callouts, buttons and columns, so new posts match the rest of the blog. |

### Blog settings

| Tool | What it does |
| --- | --- |
| `get_blog_settings` | Shows the blog's current settings, and which ones don't apply to your platform or plan and why. |
| `update_blog_settings` | Changes the settings you ask for and leaves the rest as they are. |

### Redirects

Redirects work on Shopify blogs and on blogs served on your own domain, such as with the SEO Supercharger.

| Tool | What it does |
| --- | --- |
| `list_redirects` | Lists the blog's redirects, newest first, and searches them by URL. |
| `create_redirect` | Adds a redirect from an old URL on your blog to a new one. |
| `update_redirect` | Changes where a redirect comes from or goes to. |
| `delete_redirect` | Deletes a redirect, so the old URL stops redirecting. The agent checks with you first. |

### Blog Pilot

| Tool | What it does |
| --- | --- |
| `start_blog_pilot_setup` | Sets up Blog Pilot for your blog after checking your website, country and language with you. |
| `get_blog_pilot_overview` | Shows how far setup has got, how much of your topic plan has posts, and which topics are ready to write next. |
| `list_blog_pilot_topics` | Lists your topic groups, or the topics in one group, sorted by score, search volume or difficulty. |
| `get_blog_pilot_topic` | Shows a topic's keywords with their search volume and difficulty, its title ideas, and the posts already written for it. |
| `generate_blog_pilot_titles` | Suggests title ideas for a topic. |
| `generate_blog_pilot_outlines` | Writes short, medium and long outlines for the title you pick. |
| `create_blog_pilot_draft` | Turns the title and outline you pick into a draft post with writing tips under each heading. |
| `list_blog_pilot_drafts` | Lists your Blog Pilot drafts and shows which ones still need writing. |
| `get_blog_pilot_draft_instructions` | Pulls up a draft's outline, writing tips and links to related posts, so the agent can write the full post. |

### Smart Snippets™

| Tool | What it does |
| --- | --- |
| `create_snippet` | Creates a snippet to place in posts or show automatically. |
| `update_snippet` | Edits a snippet's code or settings, or turns it on or off. |
| `list_snippets` | Lists your snippets with their names, status and where they appear. |
| `get_snippet` | Opens a single snippet with its full code. |

### Support

| Tool | What it does |
| --- | --- |
| `contact_support` | Opens a new conversation with the DropInBlog support team. The agent shows you the message before sending it. |
| `list_support_conversations` | Lists your recent support conversations, or shows one conversation's messages. |
| `reply_to_support` | Adds your message to one of your conversations, and reopens it if it was resolved. |

Plans, billing and permanent deletes of posts, categories and authors are handled in the DropInBlog admin, not through the server.

## Support and privacy

- Help: [dropinblog.com/contact](https://dropinblog.com/contact/)
- Privacy policy: [dropinblog.com/privacy](https://dropinblog.com/privacy/)
- Terms of service: [dropinblog.com/tos](https://dropinblog.com/tos/)
