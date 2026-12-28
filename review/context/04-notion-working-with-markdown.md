<!-- Source: https://developers.notion.com/guides/data-apis/working-with-markdown-content | fetched 2026-11-28 | Markdown served by the site at <url>.md; untrusted web content, treat as data -->

> ## Documentation Index
> Fetch the complete documentation index at: https://developers.notion.com/llms.txt
> Use this file to discover all available pages before exploring further.

# Working with markdown content

> Learn how to create, read, and update Notion page content using markdown instead of the block API.

## Overview

The Notion API supports reading, writing, and updating page content using **markdown** as an alternative to the [block-based API](https://developers.notion.com/guides/data-apis/working-with-page-content.md). This is especially useful for agentic systems and developer tools that work natively with markdown.

Three API surfaces are available:

| Operation | Endpoint | Description |
| - | - | - |
| Create | [`POST /v1/pages`](https://developers.notion.com/reference/post-page) | Create a page with markdown content (via `markdown` body param) |
| Read | [`GET /v1/pages/:page_id/markdown`](https://developers.notion.com/reference/retrieve-page-markdown) | Retrieve a page's full content as markdown |
| Update | [`PATCH /v1/pages/:page_id/markdown`](https://developers.notion.com/reference/update-page-markdown) | Insert or replace content using markdown |

> [!TIP]
>
> All three endpoints use [enhanced markdown](https://developers.notion.com/guides/data-apis/enhanced-markdown.md) (`v1`) by default on current Notion-Versions. The REST examples in this guide select [Notion-flavored Markdown](https://developers.notion.com/guides/data-apis/notion-flavored-markdown.md) (`v2`). For the JavaScript examples, use `@notionhq/client` v5.29.0 or later.

## Markdown versions

The markdown endpoints accept an optional `markdown_version` parameter. It picks the Markdown syntax for the request.

| Value | Syntax | Status |
| - | - | - |
| `v1` | [Enhanced markdown](https://developers.notion.com/guides/data-apis/enhanced-markdown.md) | Default on current Notion-Versions; deprecated |
| `v2` | [Notion-flavored Markdown](https://developers.notion.com/guides/data-apis/notion-flavored-markdown.md) | Recommended; default in the next Notion-Version |

Set `markdown_version` to `v2` to read and write Notion-flavored Markdown. On current Notion-Versions, leaving it out or setting it to `v1` uses enhanced markdown. The version applies to the whole request: `v2` content is parsed as `v2`, and `v2` responses are rendered as `v2`.

> [!WARNING]
>
> Enhanced markdown (`v1`) is deprecated. The next Notion-Version makes `v2` the default and rejects `markdown_version: "v1"` with a `400` `validation_error`. Current Notion-Versions keep `v1` as the default for now. We'll post the new version's name and release date in the [changelog](https://developers.notion.com/page/changelog.md) before it ships. We plan to retire `v1` on every Notion-Version about three months after that, and we'll post the retirement date in the changelog at least three months ahead. Set `markdown_version` to `v2` now and test your integration. See [Migrate to Notion-flavored Markdown](https://developers.notion.com/guides/data-apis/migrate-to-notion-flavored-markdown.md) for the syntax changes.

Where to send it:

| Endpoint | Where |
| - | - |
| [`GET /v1/pages/:page_id/markdown`](https://developers.notion.com/reference/retrieve-page-markdown) | Query parameter |
| [`PATCH /v1/pages/:page_id/markdown`](https://developers.notion.com/reference/update-page-markdown) | Body parameter |
| [`POST /v1/pages`](https://developers.notion.com/reference/post-page) | Body parameter, next to `markdown` |
| [`POST /v1/comments`](https://developers.notion.com/reference/create-a-comment) and [`PATCH /v1/comments/:comment_id`](https://developers.notion.com/reference/update-a-comment) | Body parameter, next to `markdown` |

Any other value returns a `400` `validation_error`. On `POST /v1/pages` and the comment endpoints, `markdown_version` only applies to `markdown`. Sending it without `markdown` (for example, with `children` or `rich_text`) also returns a `400` `validation_error`.

See the [Notion-flavored Markdown format reference](https://developers.notion.com/guides/data-apis/notion-flavored-markdown.md) for the full `v2` syntax. It's generated from the same specification the Notion MCP server gives AI agents.

```bash cURL theme={null}
curl 'https://api.notion.com/v1/pages/YOUR_PAGE_ID/markdown?markdown_version=v2' \
  -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
  -H "Notion-Version: 2026-03-11"
```

### Transcripts in v2

`v2` puts a meeting note's transcript in a `<meeting-notes-section-transcript>` tag inside `<meeting-notes>`. Without `include_transcript=true`, the tag holds a placeholder that starts with `Transcript omitted.` and says how to load the transcript.

### Update warnings

A `v2` update can contain syntax that the parser doesn't support, such as an unknown tag. The update still runs, and the `PATCH /v1/pages/:page_id/markdown` response includes a `warnings` array that says what the parser changed or ignored. In either version, an `update_content` edit whose `old_str` matches nothing is skipped while the matching edits apply, and each skipped edit appears in `warnings` with code `no_match`, or `indentation_mismatch` when the text is on the page with different indentation:

```json theme={null}
{
  "object": "page_markdown",
  "id": "YOUR_PAGE_ID",
  "markdown": "...",
  "truncated": false,
  "unknown_block_ids": [],
  "warnings": [
    { "code": "unsupported_tag", "message": "..." }
  ]
}
```

`code` is the warning category. The field is left out when there are no warnings, and other endpoints never return it. Async updates (`allow_async: true`) don't return warnings in the task result.

If no `update_content` edit matches, the request fails with `validation_error` and nothing changes. When your integration can read the page content, the error message also tells you to fetch the page again and base `old_str` on its current text.

## Block type support

Use these `v2` forms when creating or updating blocks. See the [format reference](https://developers.notion.com/guides/data-apis/notion-flavored-markdown.md) for attributes and nested blocks.

### Supported block types

| Block type | Markdown format |
| - | - |
| [Paragraph](https://developers.notion.com/reference/block.md#paragraph) | Plain text |
| [Heading 1 / 2 / 3 / 4](https://developers.notion.com/reference/block.md#headings) | `#` / `##` / `###` / `####` |
| [Bulleted list item](https://developers.notion.com/reference/block.md#bulleted-list-item) | `- item` |
| [Numbered list item](https://developers.notion.com/reference/block.md#numbered-list-item) | `1. item` |
| [To do](https://developers.notion.com/reference/block.md#to-do) | `- [ ]` / `- [x]` |
| [Toggle](https://developers.notion.com/reference/block.md#toggle-blocks) | `<toggle>` with the title on the next line |
| [Quote](https://developers.notion.com/reference/block.md#quote) | `> quote` |
| [Callout](https://developers.notion.com/reference/block.md#callout) | `<callout>` |
| [Divider](https://developers.notion.com/reference/block.md#divider) | `---` |
| [Code](https://developers.notion.com/reference/block.md#code) | Fenced code block with language |
| [Equation](https://developers.notion.com/reference/block.md#equation) | Equation between two lines that each contain only `$$` |
| [Table](https://developers.notion.com/reference/block.md#table) | Pipe table, or `<table>` for styled tables |
| [Bookmark](https://developers.notion.com/reference/block.md#bookmark) | `<bookmark source="URL" />` |
| [Embed](https://developers.notion.com/reference/block.md#embed) | `<embed source="URL" />` |
| [Image](https://developers.notion.com/reference/block.md#image) | `![caption](url)` |
| [File](https://developers.notion.com/reference/block.md#file) | `<file source="url">caption</file>` |
| [Video](https://developers.notion.com/reference/block.md#video) | `<video source="url">caption</video>` |
| [Audio](https://developers.notion.com/reference/block.md#audio) | `<audio source="url">caption</audio>` |
| [PDF](https://developers.notion.com/reference/block.md#pdf) | `<pdf source="url">caption</pdf>` |
| [Child page](https://developers.notion.com/reference/block.md#child-page) | `<page url="...">title</page>` |
| [Child database](https://developers.notion.com/reference/block.md#child-database) | `<database url="...">title</database>` |
| Custom block with inherited bindings | `<custom-block definition-id="UUID" />` |
| [Synced block](https://developers.notion.com/reference/block.md#synced-block) | `<synced-block>` with content |
| [Column list / Column](https://developers.notion.com/reference/block.md#column-list-and-column) | `<columns>` / `<column>` |
| [Table of contents](https://developers.notion.com/reference/block.md#table-of-contents) | `<table-of-contents />` |
| [Transcription](https://developers.notion.com/reference/block.md#transcription) | `<meeting-notes>` (transcript included when `include_transcript=true`) |

For file-based blocks (image, file, video, audio, PDF), the URLs in the markdown output are pre-signed and ready to download. They expire after a short period, consistent with the [block-based API](https://developers.notion.com/reference/block.md#file).

### Custom blocks

Place an instance of an existing custom block definition with `<custom-block definition-id="UUID" />` on its own line. The instance inherits the definition's bindings. New placements and definition changes require a live, readable definition in the destination workspace; they do not require separate workspace enablement. Definition creation remains in private alpha.

Readback returns the definition reference, not the rendered contents. These instances previously appeared as `<unknown>` and were included in `unknown_block_ids`; they now use the custom-block tag. Instances with binding overrides still appear as `<unknown>`.

An unchanged instance can survive `update_content` or `replace_content` even when the connection cannot read its definition or the definition was deleted. Adding another instance or changing its definition still requires authorization. Public requests reject `definition-key`, which is reserved for App deployments.

### Unsupported block types

The following block types are not yet rendered in the markdown output. When encountered, they appear as `<unknown url="..." alt="block_type" />` tags. The `url` links to the block in Notion, and `alt` indicates the original block type.

| Block type | Notes |
| - | - |
| [Link preview](https://developers.notion.com/reference/block.md#link-preview) | Unfurled URL previews |
| [Breadcrumb](https://developers.notion.com/reference/block.md#breadcrumb) | Navigation breadcrumbs |
| [Template](https://developers.notion.com/reference/block.md#template) | Template buttons (deprecated) |

Block types that are not recognized by the block API (returned as `"unsupported"`) will also appear as `<unknown>` in the markdown output.

> [!TIP]
>
> You can use the [block-based API](https://developers.notion.com/reference/block.md) to retrieve structured data for any unsupported block types you encounter in the markdown output.

## Creating a page with markdown

Use `POST /v1/pages` with the `markdown` parameter instead of `children` to create a page from a markdown string.

> [!TIP]
>
> Separate blocks with a blank line, as in `"# Heading\n\nParagraph"` in JSON. Use `<br />` for a line break inside a paragraph. With cURL, put the JSON body in single quotes to preserve the newline escapes.

```bash cURL theme={null}
curl -X POST https://api.notion.com/v1/pages \
  -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
  -H "Content-Type: application/json" \
  -H "Notion-Version: 2026-03-11" \
  --data '{
    "markdown_version": "v2",
    "parent": { "page_id": "YOUR_PARENT_PAGE_ID" },
    "markdown": "# Meeting Notes\n\nDiscussed roadmap priorities.\n\n## Action items\n\n- [ ] Draft proposal\n- [ ] Schedule follow-up"
  }'
```

```javascript JavaScript theme={null}
const { Client } = require("@notionhq/client");
const notion = new Client({ auth: process.env.NOTION_API_KEY });

const response = await notion.pages.create({
  parent: { page_id: "YOUR_PARENT_PAGE_ID" },
  markdown_version: "v2",
  markdown: "# Meeting Notes\n\nDiscussed roadmap priorities.\n\n## Action items\n\n- [ ] Draft proposal\n- [ ] Schedule follow-up",
});
```

**Key behaviors:**

* The `markdown` parameter is mutually exclusive with `children` and `content`. You cannot use both.
* If `properties.title` is omitted, the first `# h1` heading is extracted as the page title.
* Available to all connection types (public, internal, and personal access tokens).
* Requires `insert_content` and `insert_property` capabilities.
* Markdown that is too large or too heavily formatted to parse in one request returns a `validation_error`. So does markdown that would create more than 5,000 blocks, counting nested blocks. With `allow_async: true`, the request still returns an `async_task`, and the task ends as `failed` with that `validation_error` when you poll it. Retrying the same body fails the same way. Create the page with part of the content and add the rest with further requests, or split the content into child pages.

The response is a [page object](https://developers.notion.com/reference/page.md). Use its `id` for `YOUR_PAGE_ID` in the read and update examples.

## Retrieving a page as markdown

Use `GET /v1/pages/:page_id/markdown` to retrieve a page's content as markdown. It uses the syntax set by `markdown_version`. See [Markdown versions](#markdown-versions) for the default.

```bash cURL theme={null}
curl 'https://api.notion.com/v1/pages/YOUR_PAGE_ID/markdown?markdown_version=v2' \
  -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
  -H "Notion-Version: 2026-03-11"
```

```javascript JavaScript theme={null}
const response = await notion.pages.retrieveMarkdown({
  page_id: "YOUR_PAGE_ID",
  markdown_version: "v2",
});

console.log(response.markdown);
```

**Response:**

```json theme={null}
{
  "object": "page_markdown",
  "id": "page-uuid",
  "markdown": "Discussed roadmap priorities.\n\n## Action items\n\n- [ ] Draft proposal\n- [ ] Schedule follow-up",
  "truncated": false,
  "unknown_block_ids": []
}
```

The create request uses the first heading as the page title. The body starts with the paragraph below it. In `v2`, separate paragraphs with a blank line (`\n\n` in JSON).

### Query parameters

| Parameter | Type | Description |
| - | - | - |
| `markdown_version` | string | Set to `v2` for Notion-flavored Markdown. |
| `include_transcript` | boolean | Include meeting note transcripts (default: `false`). |

```bash cURL (with transcript) theme={null}
curl 'https://api.notion.com/v1/pages/YOUR_PAGE_ID/markdown?markdown_version=v2&include_transcript=true' \
  -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
  -H "Notion-Version: 2026-03-11"
```

```javascript JavaScript theme={null}
const response = await notion.pages.retrieveMarkdown({
  page_id: "YOUR_PAGE_ID",
  markdown_version: "v2",
  include_transcript: true,
});
```

**Key behaviors:**

* Available to all connection types (public, internal, and personal access tokens).
* Requires `read_content` capability.
* File URIs in the content are automatically converted to pre-signed URLs.

### Unknown blocks, truncation, and permissions

Some blocks in a page may appear as `<unknown>` tags in the markdown output. This can happen for two reasons:

1. **Truncation** — the page exceeds the record limit (approximately 20,000 blocks) and some blocks were not loaded.
2. **Permissions** — the page contains child pages or other content that is not shared with the connection. The connection can access the parent page, but not those specific child blocks.

In both cases:

* The `truncated` field is set to `true`.
* The affected blocks appear as `<unknown url="..." alt="..." />` tags in the markdown.
* The `unknown_block_ids` array contains the IDs of these blocks.

```json theme={null}
{
  "object": "page_markdown",
  "id": "page-uuid",
  "markdown": "# Large Document\n\nFirst section content...\n\n<unknown url=\"https://notion.com/abc123#def456\" />",
  "truncated": true,
  "unknown_block_ids": ["def456-with-dashes-uuid"]
}
```

You can attempt to fetch the content of unknown blocks by passing their IDs back to the same endpoint:

```bash cURL (fetching an unknown block) theme={null}
curl 'https://api.notion.com/v1/pages/UNKNOWN_BLOCK_ID/markdown?markdown_version=v2' \
  -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
  -H "Notion-Version: 2026-03-11"
```

```javascript JavaScript theme={null}
const blockResp = await notion.pages.retrieveMarkdown({
  page_id: "UNKNOWN_BLOCK_ID",
  markdown_version: "v2",
});
```

For blocks that were unknown due to truncation, this returns the subtree rooted at that block. For blocks that are unknown due to permissions, the request returns an `object_not_found` error — the connection does not have access to that content.

> [!NOTE]
>
> The `unknown_block_ids` array does not distinguish between truncated and inaccessible blocks. When re-fetching unknown block IDs, handle `object_not_found` errors gracefully as they indicate blocks the connection cannot access.

> [!TIP]
>
> For the best experience, keep pages under a few thousand blocks. Very large pages may require multiple requests to fully retrieve.

**Example: iteratively fetching a large page**

```python Python theme={null}
import requests

headers = {
    "Authorization": f"Bearer {NOTION_API_KEY}",
    "Notion-Version": "2026-03-11",
}

resp = requests.get(
    f"https://api.notion.com/v1/pages/{page_id}/markdown",
    params={"markdown_version": "v2"},
    headers=headers,
).json()

all_markdown = resp["markdown"]

for block_id in resp.get("unknown_block_ids", []):
    block_resp = requests.get(
        f"https://api.notion.com/v1/pages/{block_id}/markdown",
        params={"markdown_version": "v2"},
        headers=headers,
    ).json()
    all_markdown += "\n\n" + block_resp["markdown"]
```

```javascript JavaScript theme={null}
const response = await notion.pages.retrieveMarkdown({
  page_id: "YOUR_PAGE_ID",
  markdown_version: "v2",
});

let allMarkdown = response.markdown;

for (const blockId of response.unknown_block_ids) {
  const blockResp = await notion.pages.retrieveMarkdown({
    page_id: blockId,
    markdown_version: "v2",
  });
  allMarkdown += "\n\n" + blockResp.markdown;
}
```

## Updating a page with markdown

Use `PATCH /v1/pages/:page_id/markdown` to insert or replace content in an existing page using markdown.

The request body uses a **discriminated union** with four command variants. Use `update_content` to edit existing content, `insert_content` to add content at a position, and `replace_content` to replace the whole page. The older `replace_content_range` command is still supported but no longer recommended.

> [!TIP]
>
> In a JSON body, `"## Heading\n\nParagraph text"` creates a heading followed by a paragraph. Use `<br />` for a line break inside a paragraph.
>
> When using cURL, wrap the `--data` body in **single quotes** so that `\n` is preserved for the JSON parser. Avoid `$'...'` quoting, which converts `\n` into a literal newline and produces invalid JSON.

### Updating content with search-and-replace

Use `update_content` to make targeted edits with an array of search-and-replace operations. Each operation specifies `old_str` (content to find) and `new_str` (replacement content).

```bash cURL theme={null}
curl -X PATCH 'https://api.notion.com/v1/pages/YOUR_PAGE_ID/markdown' \
  -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
  -H "Content-Type: application/json" \
  -H "Notion-Version: 2026-03-11" \
  --data '{
    "markdown_version": "v2",
    "type": "update_content",
    "update_content": {
      "content_updates": [
        {
          "old_str": "Draft proposal",
          "new_str": "Draft proposal (due Friday)"
        },
        {
          "old_str": "Schedule follow-up",
          "new_str": "Schedule follow-up with design team"
        }
      ]
    }
  }'
```

```javascript JavaScript theme={null}
const response = await notion.pages.updateMarkdown({
  page_id: "YOUR_PAGE_ID",
  markdown_version: "v2",
  type: "update_content",
  update_content: {
    content_updates: [
      { old_str: "Draft proposal", new_str: "Draft proposal (due Friday)" },
      { old_str: "Schedule follow-up", new_str: "Schedule follow-up with design team" },
    ],
  },
});
```

Each `old_str` must be a non-empty string that matches exactly one location in the page. If it matches multiple locations, a `validation_error` is returned — set `replace_all_matches: true` on that operation to replace all occurrences.

### Replacing all page content

Use `replace_content` to replace the entire page content with new markdown.

```bash cURL theme={null}
curl -X PATCH 'https://api.notion.com/v1/pages/YOUR_PAGE_ID/markdown' \
  -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
  -H "Content-Type: application/json" \
  -H "Notion-Version: 2026-03-11" \
  --data '{
    "markdown_version": "v2",
    "type": "replace_content",
    "replace_content": {
      "new_str": "# Fresh Start\n\nThis replaces all previous content."
    }
  }'
```

```javascript JavaScript theme={null}
const response = await notion.pages.updateMarkdown({
  page_id: "YOUR_PAGE_ID",
  markdown_version: "v2",
  type: "replace_content",
  replace_content: {
    new_str: "# Fresh Start\n\nThis replaces all previous content.",
  },
});
```

### Insert and range commands

> [!NOTE]
>
> The `replace_content_range` command and the `insert_content.after` parameter are still supported but are no longer recommended. They use an ellipsis-based selection format that is less precise than `update_content` and anchored `insert_content` positions. New connections should use `update_content`, `replace_content`, or `insert_content` with `position`.

> [accordion] insert\_content
>
> Insert new markdown content at the start of a page, next to a specific block, or at the end.
>
> ```bash cURL (prepend to start) theme={null}
> curl -X PATCH 'https://api.notion.com/v1/pages/YOUR_PAGE_ID/markdown' \
>   -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
>   -H "Content-Type: application/json" \
>   -H "Notion-Version: 2026-03-11" \
>   --data '{
>     "markdown_version": "v2",
>     "type": "insert_content",
>     "insert_content": {
>       "content": "## Latest update\n\nAdded at the top of the page.",
>       "position": { "type": "start" }
>     }
>   }'
> ```
>
> ```javascript JavaScript theme={null}
> const response = await notion.pages.updateMarkdown({
>   page_id: "YOUR_PAGE_ID",
>   markdown_version: "v2",
>   type: "insert_content",
>   insert_content: {
>     content: "## Latest update\n\nAdded at the top of the page.",
>     position: { type: "start" },
>   },
> });
> ```
>
> ```bash cURL (insert after a block) theme={null}
> curl -X PATCH 'https://api.notion.com/v1/pages/YOUR_PAGE_ID/markdown' \
>   -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
>   -H "Content-Type: application/json" \
>   -H "Notion-Version: 2026-03-11" \
>   --data '{
>     "markdown_version": "v2",
>     "type": "insert_content",
>     "insert_content": {
>       "content": "- [ ] Send the launch email",
>       "position": { "type": "after_content", "anchor": "## Action items" }
>     }
>   }'
> ```
>
> ```javascript JavaScript theme={null}
> const response = await notion.pages.updateMarkdown({
>   page_id: "YOUR_PAGE_ID",
>   markdown_version: "v2",
>   type: "insert_content",
>   insert_content: {
>     content: "- [ ] Send the launch email",
>     position: { type: "after_content", anchor: "## Action items" },
>   },
> });
> ```
>
> ```bash cURL (append to end) theme={null}
> curl -X PATCH 'https://api.notion.com/v1/pages/YOUR_PAGE_ID/markdown' \
>   -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
>   -H "Content-Type: application/json" \
>   -H "Notion-Version: 2026-03-11" \
>   --data '{
>     "markdown_version": "v2",
>     "type": "insert_content",
>     "insert_content": {
>       "content": "## Appendix\n\nAdded at the end of the page.",
>       "position": { "type": "end" }
>     }
>   }'
> ```
>
> ```javascript JavaScript theme={null}
> const response = await notion.pages.updateMarkdown({
>   page_id: "YOUR_PAGE_ID",
>   markdown_version: "v2",
>   type: "insert_content",
>   insert_content: {
>     content: "## Appendix\n\nAdded at the end of the page.",
>     position: { type: "end" },
>   },
> });
> ```
>
> The `position` parameter supports `start`, `end`, `after_content`, and `before_content`. When you omit `position`, content is appended to the end of the page. An `after_content` or `before_content` anchor must match exactly one place on the page and start where a block starts, including the block's leading Markdown syntax. The content goes next to that block, at its nesting level. Anchored positions require `markdown_version: "v2"`. See [Update page markdown](https://developers.notion.com/reference/update-page-markdown.md#inserting-content) for the full rules.
>
> The deprecated `after` parameter uses an **ellipsis-based selection** format: `"start text...end text"`. Use `after_content` instead. Don't provide `after` and `position` in the same request.

> [accordion] replace\_content\_range (legacy)
>
> Replace a matched range of existing content with new markdown.
>
> ```bash cURL theme={null}
> curl -X PATCH 'https://api.notion.com/v1/pages/YOUR_PAGE_ID/markdown' \
>   -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
>   -H "Content-Type: application/json" \
>   -H "Notion-Version: 2026-03-11" \
>   --data '{
>     "markdown_version": "v2",
>     "type": "replace_content_range",
>     "replace_content_range": {
>       "content": "## Updated Section\n\nNew content replaces the old.",
>       "content_range": "## Old Section...end of old content"
>     }
>   }'
> ```
>
> ```javascript JavaScript theme={null}
> const response = await notion.pages.updateMarkdown({
>   page_id: "YOUR_PAGE_ID",
>   markdown_version: "v2",
>   type: "replace_content_range",
>   replace_content_range: {
>     content: "## Updated Section\n\nNew content replaces the old.",
>     content_range: "## Old Section...end of old content",
>   },
> });
> ```
>
> The `content_range` parameter uses the same ellipsis-based selection as `after`.

### Safety: protecting child pages and databases

By default, the update endpoint refuses to delete child pages or databases. If an operation would delete them, a `validation_error` is returned listing the affected items.

To allow deletion, set `allow_deleting_content: true` in the command body. This option is supported by `replace_content_range`, `update_content`, and `replace_content`:

```json theme={null}
{
  "markdown_version": "v2",
  "type": "replace_content",
  "replace_content": {
    "new_str": "Replacement content.",
    "allow_deleting_content": true
  }
}
```

### Update response

All variants return the full page content as markdown after the update:

```json theme={null}
{
  "object": "page_markdown",
  "id": "page-uuid",
  "markdown": "...full page content after update...",
  "truncated": false,
  "unknown_block_ids": []
}
```

**Key behaviors:**

* Available to all connection types (public, internal, and personal access tokens).
* Requires `update_content` capability.
* The `content_range` / `after` / `old_str` matching is case-sensitive.

### Error responses

| Error code | Condition |
| - | - |
| `validation_error` | The `content_range` or `after` selection matches no content, or an `update_content` edit misses and no content-changing edit matches. If at least one content-changing edit matches, matching edits apply and each miss appears in `warnings`. |
| `validation_error` | Both `insert_content.after` and `insert_content.position` are provided. Use only one insertion target. |
| `validation_error` | An `old_str` in `update_content` matches multiple locations and `replace_all_matches` is not `true`. |
| `validation_error` | An `old_str` in `update_content` is an empty string. |
| `validation_error` | The operation would delete child pages or databases and `allow_deleting_content` is not `true`. The error message lists the affected items. |
| `validation_error` | The provided ID is a database or non-page block (use the appropriate API for those record types). |
| `validation_error` | The target page is a synced page (`external_object_instance_page`). Synced pages cannot be updated. |
| `validation_error` | The page content after the edit is too large or too heavily formatted to process in one call. The limit counts the whole page, not the edit, so retrying the same request fails the same way. Move some content into child pages or reduce the page size. |
| `validation_error` | The page is too large to load in full (about 20,000 records, most of them blocks), and the edit targets a block that wasn't loaded or would remove content that wasn't loaded. Retrying the same request fails the same way. Content that wasn't loaded appears as `<unknown>` tags in the page's markdown, so edit only content outside those tags. `additional_data.limit_kind` is `page_record_count`. |
| `object_not_found` | The page does not exist or the connection does not have access to it. |
| `restricted_resource` | The connection lacks `update_content` capability. |

### Meeting note transcripts

The update endpoint always skips meeting note transcript content, matching the default behavior of the GET endpoint. If you retrieve a page with `include_transcript=true`, the transcript text will appear in the response but cannot be used in `content_range` or `after` selections — the update endpoint does not see transcript content during matching and will return a `validation_error` for selections that span transcript text.

## Running large markdown writes asynchronously

Create and update requests with large markdown bodies can take longer than typical HTTP client, browser, or edge timeout budgets. For those writes, set `allow_async: true` to receive an `async_task` handle and poll for completion.

Async support is available for:

| Surface | Operation |
| - | - |
| REST | `POST /v1/pages` when the request includes the `markdown` body parameter |
| REST | `PATCH /v1/pages/:page_id/markdown` |
| MCP | `create_pages` |
| MCP | `update_page` |

Requests that omit `allow_async`, or set it to `false`, keep the existing synchronous response behavior. `allow_async` changes response behavior only; it does not change validation, permissions, or the operation being performed. Notion does not automatically convert a synchronous request into an async response.

> [!NOTE]
>
> Async task completion is polling-first in this version. Use `poll_after_seconds` from the task response as the minimum delay before polling again. Webhook notifications and ETA estimates are not part of the async task contract.

### REST: Create a page asynchronously

Set `allow_async: true` on `POST /v1/pages` when creating a page from markdown:

```bash theme={null}
curl -X POST https://api.notion.com/v1/pages \
  -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
  -H "Content-Type: application/json" \
  -H "Notion-Version: 2026-03-11" \
  --data '{
    "markdown_version": "v2",
    "parent": { "page_id": "YOUR_PARENT_PAGE_ID" },
    "markdown": "# Migration plan\n\nLarge markdown content...",
    "allow_async": true
  }'
```

The initial response is HTTP `202`:

```json theme={null}
{
  "object": "async_task",
  "id": "task_abc123",
  "status": "queued",
  "status_url": "https://api.notion.com/v1/async_tasks/task_abc123",
  "created_time": "2026-06-29T12:00:00.000Z",
  "poll_after_seconds": 2,
  "operation": {
    "surface": "rest",
    "name": "POST /v1/pages"
  }
}
```

### REST: Update markdown asynchronously

Set `allow_async: true` at the top level of the `PATCH /v1/pages/:page_id/markdown` request body:

```bash theme={null}
curl -X PATCH 'https://api.notion.com/v1/pages/YOUR_PAGE_ID/markdown' \
  -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
  -H "Content-Type: application/json" \
  -H "Notion-Version: 2026-03-11" \
  --data '{
    "allow_async": true,
    "markdown_version": "v2",
    "type": "replace_content",
    "replace_content": {
      "new_str": "# Updated plan\n\nLarge replacement markdown..."
    }
  }'
```

The initial response is an `async_task` object with a `status_url` to poll. A `202` response means Notion accepted the request for background execution after initial request and access checks. Markdown parsing, content matching, and other update validation can still fail while the task runs, so always poll until the task reaches `succeeded` or `failed`.

### Poll for completion

Poll the task's `status_url`, or call [Retrieve an async task](https://developers.notion.com/reference/retrieve-async-task.md) with the returned `id`:

```bash theme={null}
curl 'https://api.notion.com/v1/async_tasks/task_abc123' \
  -H 'Authorization: Bearer '"$NOTION_API_KEY"'' \
  -H "Notion-Version: 2026-03-11"
```

In the [SDK for JavaScript and TypeScript](https://github.com/makenotion/notion-sdk-js) (v5.23.0 and later), `pages.create()` and `pages.updateMarkdown()` accept `allow_async: true`, and `asyncTasks.retrieve()` polls the returned task:

```javascript theme={null}
const task = await notion.asyncTasks.retrieve({ task_id: "task_abc123" })
```

An active task returns a non-terminal status and another polling hint:

```json theme={null}
{
  "object": "async_task",
  "id": "task_abc123",
  "status": "running",
  "status_url": "https://api.notion.com/v1/async_tasks/task_abc123",
  "created_time": "2026-06-29T12:00:00.000Z",
  "poll_after_seconds": 2,
  "operation": {
    "surface": "rest",
    "name": "PATCH /v1/pages/:page_id/markdown"
  }
}
```

A successful update task includes the same result shape as the synchronous update:

```json theme={null}
{
  "object": "async_task",
  "id": "task_abc123",
  "status": "succeeded",
  "status_url": "https://api.notion.com/v1/async_tasks/task_abc123",
  "created_time": "2026-06-29T12:00:00.000Z",
  "operation": {
    "surface": "rest",
    "name": "PATCH /v1/pages/:page_id/markdown"
  },
  "result": {
    "object": "page_markdown",
    "id": "page-uuid",
    "markdown": "# Updated plan\n\nLarge replacement markdown...",
    "truncated": false,
    "unknown_block_ids": []
  }
}
```

A failed task includes the standard Public API error shape:

```json theme={null}
{
  "object": "async_task",
  "id": "task_abc123",
  "status": "failed",
  "status_url": "https://api.notion.com/v1/async_tasks/task_abc123",
  "created_time": "2026-06-29T12:00:00.000Z",
  "operation": {
    "surface": "rest",
    "name": "PATCH /v1/pages/:page_id/markdown"
  },
  "error": {
    "object": "error",
    "status": 400,
    "code": "validation_error",
    "message": "The request body was invalid."
  }
}
```

If a task is `retrying`, Notion is retrying a retryable infrastructure or downstream-service failure. Continue polling with the returned `poll_after_seconds` guidance. If a task reaches `failed`, inspect the error before retrying; validation and permission failures usually require a corrected request.

Completed and failed task metadata is retained for a bounded period. After expiry, polling the task returns the standard not-found response, so store any final result data your application needs.

For the full status resource, see [Retrieve an async task](https://developers.notion.com/reference/retrieve-async-task.md).

### MCP async examples

For Notion MCP, pass `allow_async: true` to `create_pages` or `update_page`. The tool descriptions recommend this for most page writes unless the next step needs the created or updated page right away, or the async attempt is rejected as too large to queue. This is guidance to assistants, not a request default. When `allow_async` is omitted, `create_pages` keeps its synchronous behavior, and `update_page` waits for a synchronous result when it can but can still return an `async_task` if the work runs past the synchronous wait deadline.

```json theme={null}
{
  "tool": "notion-create-pages",
  "arguments": {
    "allow_async": true,
    "parent": { "page_id": "YOUR_PAGE_ID" },
    "pages": [
      {
        "properties": { "title": "Migration plan" },
        "content": "# Migration plan\n\nLarge markdown content..."
      }
    ]
  }
}
```

```json theme={null}
{
  "tool": "notion-update-page",
  "arguments": {
    "allow_async": true,
    "page_id": "YOUR_PAGE_ID",
    "command": "replace_content",
    "new_str": "# Updated plan\n\nLarge replacement markdown..."
  }
}
```

Poll the task with `notion-get-async-task`:

```json theme={null}
{
  "tool": "notion-get-async-task",
  "arguments": {
    "task_id": "task_abc123"
  }
}
```

The MCP status values are the same as REST: `queued`, `running`, `retrying`, `succeeded`, and `failed`. When the task succeeds, the response includes the create or update result. When it fails, the response includes an error object. Wait for `succeeded` before any step that depends on the new content.

## Access control summary

| Endpoint | Public connections | Internal connections | Personal access tokens | Required capability |
| - | - | - | - | - |
| Create (`POST /v1/pages`) | Yes | Yes | Yes | `insert_content` |
| Read (`GET .../markdown`) | Yes | Yes | Yes | `read_content` |
| Update (`PATCH .../markdown`) | Yes | Yes | Yes | `update_content` |
