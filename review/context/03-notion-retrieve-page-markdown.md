<!-- Source: https://developers.notion.com/reference/retrieve-page-markdown | fetched 2026-11-28 | Markdown served by the site at <url>.md; untrusted web content, treat as data -->

> ## Documentation Index
> Fetch the complete documentation index at: https://developers.notion.com/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve a page as markdown

> Retrieve the content of a page rendered as markdown.

### Use cases

Use this endpoint to retrieve the full content of a Notion page as markdown, instead of working with the [block-based API](https://developers.notion.com/reference/get-block-children.md). This is especially useful for agentic systems and developer tools that work natively with markdown.

The endpoint also accepts non-navigable block IDs returned in `unknown_block_ids` from a previous truncated response. Pass these IDs to fetch additional subtrees of a large page.

### General behavior

Returns a `page_markdown` object containing the page content as a markdown string.

Set the `markdown_version` query parameter to `v2` to get [Notion-flavored Markdown](https://developers.notion.com/guides/data-apis/notion-flavored-markdown.md) instead. `v2` is recommended. `v1` is deprecated. It's the default on current Notion-Versions. See [Markdown versions](https://developers.notion.com/guides/data-apis/working-with-markdown-content.md#markdown-versions).

> [!NOTE]
>
> **Requirements**
>
> Your connection must have [read content capabilities](https://developers.notion.com/reference/capabilities.md#content-capabilities) on the target page in order to call this endpoint. To update your connection's capabilities, navigate to the [Developer portal](https://app.notion.com/developers/connections), select your connection, open the **Configuration** tab, and scroll to the Capabilities section.
>
> Attempting to call this endpoint without read content capabilities returns an HTTP response with a 403 status code.

### Unknown blocks

Some blocks may appear as `<unknown url="..." alt="..."/>` tags in the markdown output. This happens when:

* **Truncation**: The page exceeds the record limit (approximately 20,000 blocks) and some blocks could not be loaded.
* **Permissions**: The page contains child pages or other content that is not shared with the connection.
* **Unsupported block types**: Certain block types (such as bookmarks, embeds, and link previews) are [not yet supported](https://developers.notion.com/guides/data-apis/working-with-markdown-content.md#unsupported-block-types) in the markdown format.

When truncation or permissions cause unknown blocks, the `truncated` field is set to `true` and the `unknown_block_ids` array contains the affected block IDs.

You can attempt to fetch unloaded blocks by passing their IDs back to this same endpoint as the `page_id` path parameter. Blocks that are unknown due to permissions will return a 404 error since the connection does not have access.

> [!NOTE]
>
> The `unknown_block_ids` array does not distinguish between truncated and inaccessible blocks. Handle `object_not_found` errors gracefully when re-fetching unknown block IDs.

For unsupported block types, use the [block-based API](https://developers.notion.com/reference/retrieve-a-block.md) to retrieve the full structured data.

### Errors

Returns a 404 HTTP response if the page doesn't exist, or if the connection doesn't have access to the page.

Returns a 400 or 429 HTTP response if the request exceeds the [request limits](https://developers.notion.com/reference/request-limits.md).

*Each Public API endpoint can return several possible error codes. See the [Error codes section](https://developers.notion.com/reference/status-codes.md#error-codes) of the Status codes documentation for more information.*


## OpenAPI

````yaml get /v1/pages/{page_id}/markdown
openapi: 3.1.0
info:
  title: Notion API
  version: 1.0.0
  termsOfService: >-
    https://notion.notion.site/Terms-and-Privacy-28ffdd083dc3473e9c2da6ec011b58ac
servers:
  - url: https://api.notion.com
security:
  - bearerAuth: []
tags:
  - name: Agent Skills
    description: Skill and plugin directory endpoints
  - name: Databases
    description: Database endpoints
  - name: Data sources
    description: Data source endpoints
  - name: Pages
    description: Page endpoints
  - name: Async tasks
    description: Async task endpoints
  - name: Blocks
    description: Block endpoints
  - name: Comments
    description: Comment endpoints
  - name: File uploads
    description: File upload endpoints
  - name: OAuth
    description: OAuth endpoints (basic authentication)
  - name: Users
    description: User endpoints
  - name: Search
    description: Search endpoints
  - name: Views
    description: View endpoints
  - name: Agents
    description: Agent endpoints
  - name: Sessions
    description: Session endpoints
  - name: Custom emojis
    description: Custom emoji endpoints
  - name: Meeting notes
    description: Meeting notes endpoints
paths:
  /v1/pages/{page_id}/markdown:
    get:
      tags:
        - Pages
      summary: Retrieve a page as markdown
      operationId: retrieve-page-markdown
      parameters:
        - name: page_id
          in: path
          required: true
          schema:
            $ref: '#/components/schemas/idRequest'
            description: >-
              The ID of the page (or block) to retrieve as markdown.
              Non-navigable block IDs from truncated responses can be passed
              here to fetch their subtrees.
        - name: include_transcript
          in: query
          schema:
            type: boolean
            description: >-
              Whether to include meeting note transcripts. Defaults to false.
              When true, full transcripts are included; when false, a
              placeholder with the meeting note URL is shown instead.
        - name: markdown_version
          in: query
          schema:
            description: >-
              The Markdown syntax to use. `v2` is [Notion-flavored
              Markdown](/guides/data-apis/notion-flavored-markdown) and is
              recommended. `v1` is enhanced markdown. It's deprecated. It's the
              default on current Notion-Versions. The next Notion-Version
              rejects `v1` with a `400` `validation_error`.
            type: string
            enum:
              - v1
              - v2
        - $ref: '#/components/parameters/notionVersion'
      responses:
        '200':
          description: ''
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/pageMarkdownResponse'
        '400':
          $ref: '#/components/responses/error_api_400'
        '401':
          $ref: '#/components/responses/error_api_401'
        '403':
          $ref: '#/components/responses/error_api_403'
        '404':
          $ref: '#/components/responses/error_api_404'
        '406':
          $ref: '#/components/responses/error_api_406'
        '409':
          $ref: '#/components/responses/error_api_409'
        '429':
          $ref: '#/components/responses/error_api_429'
        '500':
          $ref: '#/components/responses/error_api_500'
        '503':
          $ref: '#/components/responses/error_api_503'
        '504':
          $ref: '#/components/responses/error_api_504'
        '529':
          $ref: '#/components/responses/error_api_529'
      x-codeSamples:
        - lang: javascript
          label: TypeScript SDK
          source: |-
            import { Client } from "@notionhq/client"

            const notion = new Client({ auth: process.env.NOTION_API_KEY })

            const response = await notion.pages.retrieveMarkdown({
              page_id: "b55c9c91-384d-452b-81db-d1ef79372b75"
            })

            console.log(response.markdown)
components:
  schemas:
    idRequest:
      type: string
    pageMarkdownResponse:
      type: object
      properties:
        object:
          type: string
          const: page_markdown
          description: The type of object, always 'page_markdown'.
        id:
          $ref: '#/components/schemas/idResponse'
          description: The ID of the page or block.
        markdown:
          type: string
          description: >-
            The page content as Markdown, in the syntax set by
            `markdown_version`: Notion-flavored Markdown (`v2`, recommended) or
            enhanced markdown (`v1`, deprecated, the default on current
            Notion-Versions).
        truncated:
          type: boolean
          description: >-
            Whether the content was truncated due to exceeding the record count
            limit.
        unknown_block_ids:
          type: array
          items:
            $ref: '#/components/schemas/idResponse'
          maxItems: 100
          description: >-
            Block IDs that could not be loaded (appeared as <unknown> tags in
            the markdown). Pass these IDs back to this endpoint to fetch their
            content separately.
        warnings:
          type: array
          items:
            type: object
            properties:
              code:
                type: string
                description: >-
                  The warning category, for example `unsupported_tag` or
                  `no_match`.
              message:
                type: string
                description: What the request changed, ignored, or could not match.
            additionalProperties: false
            required:
              - code
              - message
          maxItems: 100
          description: >-
            Content warnings from a synchronous update. Returned only when there
            is at least one warning.
      additionalProperties: false
      required:
        - object
        - id
        - markdown
        - truncated
        - unknown_block_ids
    idResponse:
      type: string
      format: uuid
    error_api_400:
      allOf:
        - $ref: '#/components/schemas/publicApiCommonErrorResponse'
        - type: object
          properties:
            code:
              enum:
                - invalid_json
                - invalid_request_url
                - invalid_request
                - missing_version
                - invalid_beta
                - validation_error
                - invalid_credit_limit
            status:
              const: 400
          required:
            - code
            - status
          additionalProperties: false
    error_api_401:
      allOf:
        - $ref: '#/components/schemas/publicApiCommonErrorResponse'
        - type: object
          properties:
            code:
              enum:
                - unauthorized
            status:
              const: 401
          required:
            - code
            - status
          additionalProperties: false
    error_api_403:
      oneOf:
        - allOf:
            - $ref: '#/components/schemas/publicApiCommonErrorResponse'
            - type: object
              properties:
                code:
                  enum:
                    - restricted_resource
                    - status_change_not_allowed
                status:
                  const: 403
              required:
                - code
                - status
              additionalProperties: false
        - allOf:
            - $ref: '#/components/schemas/publicApiCommonErrorResponse'
            - type: object
              properties:
                code:
                  const: workspace_credits_exhausted
                status:
                  const: 403
                additional_data:
                  type: object
                  properties:
                    tool_error_code:
                      const: workspace_credits_exhausted
                    tool_error_class:
                      const: entitlement_required
                    tool_error_retryable:
                      const: 'false'
                    recovery_kind:
                      enum:
                        - contact_workspace_owner
                        - open_workspace_credit_settings
                      description: The recovery action selected by Notion for the caller.
                    recovery_url:
                      type: string
                      format: uri
                      description: >-
                        Present when recovery_kind directs the caller to a
                        settings page.
                  required:
                    - tool_error_code
                    - tool_error_class
                    - tool_error_retryable
                    - recovery_kind
                  additionalProperties:
                    oneOf:
                      - type: string
                      - type: array
                        items:
                          type: string
              required:
                - code
                - status
                - additional_data
        - allOf:
            - $ref: '#/components/schemas/publicApiCommonErrorResponse'
            - type: object
              properties:
                code:
                  const: agent_credit_limit_reached
                status:
                  const: 403
                additional_data:
                  type: object
                  properties:
                    tool_error_code:
                      const: agent_credit_limit_reached
                    tool_error_class:
                      const: entitlement_required
                    tool_error_retryable:
                      const: 'false'
                    recovery_kind:
                      enum:
                        - contact_workspace_owner
                        - none
                        - open_agent_settings
                        - request_agent_limit_increase
                        - request_pending
                      description: The recovery action selected by Notion for the caller.
                    recovery_url:
                      type: string
                      format: uri
                      description: >-
                        Present when recovery_kind directs the caller to a
                        settings page.
                  required:
                    - tool_error_code
                    - tool_error_class
                    - tool_error_retryable
                    - recovery_kind
                  additionalProperties:
                    oneOf:
                      - type: string
                      - type: array
                        items:
                          type: string
              required:
                - code
                - status
                - additional_data
    error_api_404:
      allOf:
        - $ref: '#/components/schemas/publicApiCommonErrorResponse'
        - type: object
          properties:
            code:
              enum:
                - object_not_found
                - directory_not_found
            status:
              const: 404
          required:
            - code
            - status
          additionalProperties: false
    error_api_406:
      allOf:
        - $ref: '#/components/schemas/publicApiCommonErrorResponse'
        - type: object
          properties:
            code:
              enum:
                - row_limit_exceeded
            status:
              const: 406
          required:
            - code
            - status
          additionalProperties: false
    error_api_409:
      allOf:
        - $ref: '#/components/schemas/publicApiCommonErrorResponse'
        - type: object
          properties:
            code:
              enum:
                - conflict_error
                - idempotency_key_reused
                - agent_deleted
            status:
              const: 409
          required:
            - code
            - status
          additionalProperties: false
    error_api_429:
      allOf:
        - $ref: '#/components/schemas/publicApiCommonErrorResponse'
        - type: object
          properties:
            code:
              enum:
                - rate_limited
            status:
              const: 429
          required:
            - code
            - status
          additionalProperties: false
    error_api_500:
      allOf:
        - $ref: '#/components/schemas/publicApiCommonErrorResponse'
        - type: object
          properties:
            code:
              enum:
                - internal_server_error
            status:
              const: 500
          required:
            - code
            - status
          additionalProperties: false
    error_api_503:
      allOf:
        - $ref: '#/components/schemas/publicApiCommonErrorResponse'
        - type: object
          properties:
            code:
              enum:
                - service_unavailable
            status:
              const: 503
          required:
            - code
            - status
          additionalProperties: false
    error_api_504:
      allOf:
        - $ref: '#/components/schemas/publicApiCommonErrorResponse'
        - type: object
          properties:
            code:
              enum:
                - gateway_timeout
            status:
              const: 504
          required:
            - code
            - status
          additionalProperties: false
    error_api_529:
      allOf:
        - $ref: '#/components/schemas/publicApiCommonErrorResponse'
        - type: object
          properties:
            code:
              enum:
                - service_overload
            status:
              const: 529
          required:
            - code
            - status
          additionalProperties: false
    publicApiCommonErrorResponse:
      type: object
      properties:
        object:
          const: error
        message:
          type: string
        additional_data:
          type: object
          additionalProperties:
            oneOf:
              - type: string
              - type: array
                items:
                  type: string
      required:
        - object
        - message
  parameters:
    notionVersion:
      name: Notion-Version
      in: header
      required: true
      schema:
        enum:
          - '2026-03-11'
      description: >-
        The [API version](/reference/versioning) to use for this request. The
        latest version is `2026-03-11`.
  responses:
    error_api_400:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_400'
    error_api_401:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_401'
    error_api_403:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_403'
    error_api_404:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_404'
    error_api_406:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_406'
    error_api_409:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_409'
    error_api_429:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_429'
    error_api_500:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_500'
    error_api_503:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_503'
    error_api_504:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_504'
    error_api_529:
      description: ''
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/error_api_529'
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer

````