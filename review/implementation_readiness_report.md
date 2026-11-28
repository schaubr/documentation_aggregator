# Goldfish Review Report: Stage 9, Implementation Readiness Test (round 2)

**Target:** `docs/designs/documentation-aggregator.md` (DetailedRange, lines 695-1018, after the post-review decisions)
**Context:** `review/context/` files 01-17, plus 18 (Atlassian, API tokens with scopes), which the main context added while verifying a finding
**Standards:** `egm-implementation-readiness` and `egm-codebase-details` used `implementation-readiness-standard`; `egm-style` had none.
**Round 1:** commit `602e564` (same file name). This is the one re-audit the skill allows for this stage.

## Reviewer Status

| Reviewer | Status | Blocker | Major | Nit |
| --- | --- | --- | --- | --- |
| `egm-implementation-readiness` (IR) | completed | 2 | 14 | 15 |
| `egm-codebase-details` (CD) | completed | 0 | 17 | 18 |
| `egm-style` (S9) | completed | 0 | 6 | 25 |

## Verdict

**Not implementation-ready yet, but the problems have moved.** The round-1 Blockers are all fixed or moot: the signed-URL hash, the double retry, the CQL bypass and the probe cache. So are the phase ordering, `markdown_version`, `base_url` and everything that came with search. What remains is concentrated in **the Confluence adapter** (both Blockers) and in **contracts the plan still leaves to the implementer**: tool outputs, error mapping, the audit entry and chunk bounds.

After deduplication: **2 Blockers (both confirmed), 21 Majors, 8 Nit clusters.** One re-raised finding is settled by an author decision and not reopened (see "Settled").

## Verified by the main context

The reviewers marked several premises as unverified. The main context tested the load-bearing ones:

| Claim | How checked | Result |
| --- | --- | --- |
| A self-closing Confluence macro swallows the rest of the page (R2-B1) | Spike: turndown 7.2.0 on Node, `<p>Intro</p><ac:structured-macro ac:name="toc"/><h2>Decision</h2><p>We chose X.</p>` | **Confirmed.** "Decision / We chose X." became the macro's content and was replaced by the placeholder. |
| Code-macro CDATA bodies are dropped (R2-B1) | Same spike, code macro with `<![CDATA[if (a < b && c) …]]>` | **Confirmed.** Only the `js` language parameter survived. |
| Scoped Atlassian API tokens need the `api.atlassian.com` gateway (R2-B2) | Atlassian's "Manage API tokens" page, saved as context 18 | **Confirmed.** "You need to call the Atlassian API to use API tokens with scopes for … Confluence `https://api.atlassian.com/ex/confluence/{cloudId}`" (context 18, lines 30-31). |
| turndown core has no table rule (R2-M12) | Spike: a 2×2 table | **Confirmed.** It came out as `A\n\nB\n\n1\n\n2`, with all structure lost. |
| `marked` emits an unclosed `<input>` for task lists (R2-M11) | Spike: marked 15.0.12 (the plan pins ^18; not checked) | **Confirmed.** `<input disabled="" type="checkbox">`. |
| The `normaliseUrls` regex strips signed URLs (R2-N4) | Spike on an S3-style signed URL | **Works.** It only misbehaves on a URL with two `?`, where it strips from the last one. Nit. |

## Status of round-1 findings

| Round 1 | Status now |
| --- | --- |
| R-B1 signed-URL version hash | **Fixed** (`normaliseUrls`, test 24). Regex edge case: R2-N4. |
| R-B2 two retry layers | **Fixed** (Notion SDK owns retries; Confluence `withRetry429`). Retry scope: R2-M14. |
| R-B3 CQL space bypass | **Moot** (`query` cut). |
| R-B4 probe cache crosses profiles | **Fixed** (no cache; cross-profile test in item 22). |
| R-M1 phases don't build | **Fixed** (renumbered build order). Not re-raised. |
| R-M2 chunk/cache/`truncated` | Cache part **fixed**; loop, bounds and the double meaning of `truncated` **open**: R2-M9. |
| R-M3 `markdown_version` | **Fixed** (CD confirmed the placement against context 04, lines 42-51). |
| R-M4 `base_url` + `/wiki` | **Fixed.** Superseded by the auth Blocker R2-B2. |
| R-M5 blog posts; R-M6/M7/M8 browse and query; R-M15 eval; R-M19 index | **Moot** (cut). |
| R-M9 write contracts | **Open**: R2-M1, R2-M2, R2-M3. |
| R-M10 errors and audit | **Open**: R2-M4, R2-M5. |
| R-M11 storage → Markdown | **Open, now a confirmed Blocker**: R2-B1 (and R2-M12 for tables). |
| R-M12 Markdown → storage | **Open, confirmed**: R2-M11. |
| R-M13 search timeout | **Moot** (no search). |
| R-M14 profile-boundary tests | Mostly **moot** (no `sources` argument). New boundary gaps: R2-M7, R2-M8. |
| R-M16 model-facing text | **Open**: R2-N3. |
| R-M17 tests and coverage; R-M23 lockfile | **Open**: R2-M17. |
| R-M18 redaction | **Open**: R2-N1. |
| R-M20 `hasMacros` too narrow | **Settled** by author decision (Confluence behaviour kept). Re-raised as CD-M3 and not reopened. |
| R-M21 markers and structured output | **Open**: R2-M10. |
| R-M22 scoped-token gateway | **Open, now a confirmed Blocker**: R2-B2. |
| R-M24 stdout rule | **Open**: R2-M20. |
| R-N1 to R-N8 | Partly moot (search). The rest carry into R2-M15, R2-M16, R2-M18 and R2-N1 to R2-N8. |

---

## Blockers

### R2-B1. Confluence storage → Markdown loses most of a page after a self-closing macro, and drops code
* **Raw:** IR-B1, CD-M11 (a) · **Confirmed by spike**
* **Scope:** item 8 (774-776), item 13 (843-844), test 23 (950-955); the "no other packages" rule (713)
* **Problem:** turndown parses storage XHTML as HTML5. Self-closing storage elements such as `<ac:structured-macro ac:name="toc"/>` are not HTML void elements, so they stay open and absorb every sibling that follows. The unknown-macro rule then replaces that whole content with `[Confluence macro: toc]`. A table of contents at the top of a page is common. CDATA in `ac:plain-text-body` is parsed as a comment and dropped, so code blocks come out empty. None of the listed fixtures uses either form, so the tests pass while `fetch` is broken.
* **Fix:** a pre-pass in `storageToMarkdown` that runs before turndown:
  1. Expand self-closing namespaced tags: `/<((?:ac|ri):[\w-]+)([^>]*?)\s*\/>/g` → `<$1$2></$1>`.
  2. Replace each `<![CDATA[x]]>` with HTML-escaped `x`.
  3. The code rule reads `ac:parameter[ac:name="language"]` and the `ac:plain-text-body` text, and emits a fenced block.
  4. Add fixtures: a self-closing `toc` followed by content that must survive, and a code macro whose CDATA contains `<` and `&`.

### R2-B2. A scoped Atlassian token cannot call the site URL
* **Raw:** IR-B2, CD-M1 (problem 1) · **Confirmed** (context 18, lines 30-31)
* **Scope:** README item 19 (905-906), item 13 (838-840), item 5 (744-747), verification (1011); threats row 620
* **Problem:** The README says to create a *scoped* token. The adapter sends Basic auth to `<base_url>/wiki/...`. Atlassian requires scoped tokens to call `https://api.atlassian.com/ex/confluence/{cloudId}`. Every Confluence call would fail, so `check` can't print OK and the end-to-end step fails.
* **Fix:** the author picks one:
  * **(a) Unscoped (classic) token** against `base_url`. Change line 905, and the "Scoped Atlassian API tokens" control in threats row 620, which then no longer holds.
  * **(b) Scoped token:** add `cloud_id` to the Confluence source (item 5, test 21). Build API URLs as `https://api.atlassian.com/ex/confluence/<cloud_id>/wiki/api/v2/...`. Keep `base_url` for URL host matching and page links. List the exact scopes in the README, and assert the URL scheme in test 25. This keeps the least-privilege control in the threats table, so it's the safer choice.

---

## Majors

### R2-M1. Tool output contract is undefined, and the adapter interface can't supply it
* **Raw:** IR-M1, CD-M5
* **Scope:** item 9 (789-791) and interface 336-344; tools 351-357; items 14-15 (857-871); Goal 92-94
* **Fix:** adapter returns `createPage → {ref, url}`, `updatePage → {ref, url, version}`, `addComment → {commentId}`. Tool outputs: `list_sources {profiles:[{profile,label,sources:[{id,label,type,access,available,unavailableReason?}]}]}`, `create_page {profile,source,ref,url}`, `update_page {profile,source,ref,url,version}` and `add_comment {profile,source,ref,commentId}`, so every result names its profile, as the Goal requires. Notion URLs come from the page object's `url`; Confluence URLs from `_links` (unverified).

### R2-M2. The version returned by an update is unspecified
* **Raw:** IR-M3, CD-M6
* **Scope:** item 12 (830-831); interface 340
* **Problem:** The Notion PATCH response has no `last_edited_time` (context 04, 571-581). Reusing the pre-write time, or hashing the PATCH Markdown un-normalised, makes the next `update_page` fail.
* **Fix:** after the PATCH, call `pages.retrieve` and `pages.retrieveMarkdown` again, and build the version with the same helper `fetch` uses. Confluence returns the PUT response's `version.number`. Test 24: a second update using the returned version succeeds.

### R2-M3. Request bodies aren't written out, and Notion create ignores `title`
* **Raw:** CD-M7, CD-M12, IR-N2, IR-N3, CD-N6, CD-N10
* **Scope:** items 12-13 (829-831, 844-849)
* **Problem:** Without `properties.title`, Notion takes the first `# h1` as the title, so the tool's `title` is silently ignored (context 04, 181). The Confluence POST, PUT and footer-comment bodies are unspecified, and the PUT must resend the current title. After a 409, CUJ 3 needs a re-read to report the current version. `expectedVersion` must be `z.string()`, because Notion versions contain `|`.
* **Fix:** write all bodies out: Notion `properties.title`, `insert_content: {content}` (no `position` means end, context 04, 515), `replace_content: {new_str}`. Confluence POST `{spaceId,parentId,status:"current",title,body:{representation:"storage",value}}`, PUT `{id,status:"current",title,version:{number:n+1},body}`, comment `{pageId,body}`. Re-read on 409.

### R2-M4. Every backend error reaches the model as "Internal error"
* **Raw:** IR-M2, CD-M2, CD-N7, CD-N8, CD-N18 (error helpers)
* **Scope:** items 4, 12, 13, 16 (733-736, 830-833, 879-881)
* **Problem:** No mapping says which responses become a `UserError`. Expected cases therefore become "Internal error": not shared or not found, 403 on a page the token can read but not edit (the normal case under "any page the token can edit"), a duplicate title, Notion refusing to delete child pages, block limits, a revoked token. A Notion write that was saved but answered 503 (context 02, 213-239) invites a duplicate retry, because the SDK doesn't retry POST or PATCH 503s.
* **Fix:** a status/`code` → message table in items 12 and 13, using the SDK's error classes. Write 503 → "may have been saved; fetch before retrying". Errors with no source → plain "Internal error". One test per row.

### R2-M5. Audit entry contract is undefined, and backend errors aren't audited
* **Raw:** IR-M9, S9-M5, CD-N12
* **Scope:** items 11 and 15 (813-816, 870-871) vs 449-451, 623
* **Fix:** `UserError(code, message)`. Entry `{time, tool, profile, source|null, ref|null, mode|null, outcome: ok|refused|error, code|null}` with an enumerated code list. Audit every attempt in a `finally`. If the audit append fails after a successful write, return success and log to stderr; returning an error would invite a duplicate write.

### R2-M6. Notion `replace` has no data-loss guard
* **Raw:** IR-M4, CD-M2 (`allow_deleting_content` part)
* **Scope:** item 12 (830-831)
* **Problem:** Confluence has its macro guard (kept by decision), but Notion has none. v2 Markdown renders link previews, synced or unsupported blocks and unshared child content as `<unknown …/>` (context 04, 131-141, 250-259), which a `replace` deletes. The plan doesn't say that `allow_deleting_content` is never sent.
* **Fix:** never send `allow_deleting_content`, which also makes "No deletes" hold. Refuse `replace` when the current Markdown contains `<unknown` or `truncated` is true ("use append"). Add a test. *This sits next to the "keep `update_page` as it is" decision. If you want Notion `replace` unguarded too, record it as settled.*

### R2-M7. `resolveTarget` leaves URL recognition, unavailable sources and probe errors open
* **Raw:** IR-M6, CD-M15, CD-N17, IR-N12
* **Scope:** item 10 (796-804), item 12 (832-833); 248-251, 321
* **Fix:** list the Notion hosts (`notion.so`, `www.notion.so`, `notion.com`, `www.notion.com`, `app.notion.com`, `*.notion.site`). Take the 32 hex characters of the URL **path** (not `?v=` or `#` anchors), and use `?p=` if it holds an id. List the Confluence URL forms that are accepted, with refusal text for the rest. A `kb://` ref to an unavailable source names its Keychain entry. `probe` returns `false` only on 403/404, and anything else surfaces as an error. Coerce numeric YAML ids in `create_allowlist` to strings. Reject two Confluence sources with the same host in one profile. Add tests to item 22.

### R2-M8. Ref ids aren't validated (path traversal)
* **Raw:** IR-M7 (new this round)
* **Scope:** item 10 (796-798); OWASP context 11, line 113
* **Problem:** `kb://conf-a/123/../../../rest/api/...` becomes a request to another endpoint on the same site. For `update_page`, that's a PUT to an arbitrary path, and injected page text can drive it.
* **Fix:** accept Confluence ids matching `^\d+$` and Notion ids of 32 hex characters only. `encodeURIComponent` every path segment. Add tests to item 22.

### R2-M9. The chunking contract can loop, and `truncated` still means two things
* **Raw:** S9-M2, IR-M8, CD-M14, CD-N9
* **Scope:** item 8 (780-781), `Doc` 305-309, 375-376
* **Fix:** cut hard at `maxChars` when there's no line break. Offsets count raw Markdown, and an offset past the end is a `UserError`. Bound `maxChars` in zod (for example 1,000 to 100,000, default 20,000). `truncated` means Notion truncation only; `nextOffset` alone signals more chunks. The header and markers appear on every chunk. Add a long-line test.

### R2-M10. The untrusted-content markers can be spoofed, and the structured `Doc` bypasses them
* **Raw:** IR-M10, CD-M4
* **Scope:** item 8 (782-784), item 14 (859-861); threats row 617
* **Fix:** a per-call `crypto.randomUUID()` nonce in both marker lines. Either drop `markdown` from the structured output or put the wrapped text there; that also stops each chunk being sent twice. Test both.

### R2-M11. `markdownToStorage` produces invalid XHTML for task lists and passes raw HTML
* **Raw:** IR-M11, CD-M9, S9-M4 · **Confirmed by spike**
* **Scope:** item 8 (777-779), test 23 (955-956)
* **Fix:** self-close the full void set with one regex (`area|base|br|col|embed|hr|img|input|link|meta|source|track|wbr`), escape raw HTML through marked's `renderer.html`, and drop "so the result is valid XHTML" unless a test parses it as XML. Add task-list and raw-HTML fixtures. Meeting summaries (CUJ 2) usually contain task lists.

### R2-M12. Tables have no conversion rule
* **Raw:** CD-M10 · **Confirmed by spike**
* **Scope:** item 1 (713), item 8 (774-776), test 23 (953-954)
* **Fix:** pick one: (a) add `turndown-plugin-gfm` (its `tables` rule), or (b) `turndownService.keep(["table"])`, which passes tables through as HTML with no new package. State the expected `.md` of the table fixture.

### R2-M13. CUJ 1's child-page navigation doesn't work on Confluence
* **Raw:** IR-M12, CD-M11 (b)
* **Scope:** CUJ 1 (141-146), item 13 (843-844); end-to-end run (1012)
* **Problem:** Confluence page links are `<ac:link><ri:page ri:content-title=…/>`, which carry no id or URL, and child lists use the `children` macro (a placeholder). Neither gives a link `resolveTarget` accepts. Notion works (`<page url>`, context 04, 113).
* **Fix:** either append a "Child pages" list from the v2 children endpoint to the Confluence `Doc` (one extra request; endpoint name unverified), or state in CUJ 1 and the Non-Goals that Confluence pages need a link from the user.

### R2-M14. The Confluence retry rule goes against Atlassian's guidance
* **Raw:** CD-M13, IR-N4, CD-M17 (sleep part)
* **Scope:** item 13 (840-842), test 25 (977-979)
* **Fix:** retry only GET and PUT. Atlassian: "only retry if the API is idempotent and the response includes a Retry-After header" (context 07, 536-538). A 429 without `Retry-After` is not retried. Make `sleep` injectable so test 25 doesn't wait in real time.

### R2-M15. Where `Doc` fields come from is unspecified
* **Raw:** CD-M8, IR-N1
* **Fix:** Notion `title` is the joined `plain_text` of the property whose `type` is `title`, `url` is `page.url`, `lastEdited` is `last_edited_time`. Confluence `title`, `url` = `base_url` + `/wiki` + `_links.webui`, `lastEdited` = `version.createdAt` (Confluence names unverified).

### R2-M16. Profile `label` is used but not in the config schema
* **Raw:** IR-M5
* **Fix:** add an optional `label` (default: the profile name) to item 5, item 18 and test 21.

### R2-M17. Files, tests and coverage gate are incomplete
* **Raw:** IR-M13, CD-M16, CD-M17, CD-N2, CD-N15, CD-N16, IR-N10
* **Fix:** add `package-lock.json` (needed by `npm ci`), `vitest.config.ts` with per-directory 85% thresholds, `test/helpers/fakeFetch.ts` and `fakeAdapter.ts` with their interfaces, and `test/policy.test.ts` and `test/secrets.test.ts` (`execFile` mocked). List the fixture files by name, not a glob. Set `"include": ["src"]` and type-check tests separately.

### R2-M18. README credential setup is incomplete
* **Raw:** IR-M14, CD-M1 (problem 2), CD-N13, IR-N8
* **Fix:** list the Notion capabilities (read content, update content, insert content, insert comments; context 04, 183, 245, 586) and the Atlassian token type and scopes per R2-B2. Ask for read-only tokens for `read` sources (OWASP context 11, 61). Register with `claude mcp add --scope user kb …`, so the server's scope matches the user-level `ask` rules. Add the link to this design that item 20 promises.

### R2-M19. `fetch` names three different things
* **Raw:** S9-M1
* **Fix:** "injectable HTTP function" (or `httpFetch`), `Adapter.fetch`, and "the `fetch` tool" (lines 822, 838, 842, 859, 961-971).

### R2-M20. The stdout rule contradicts `check`
* **Raw:** S9-M3, CD-N4
* **Fix:** "During `serve`, only the MCP transport writes to stdout; `check` prints its per-source lines to stdout."

### R2-M21. "Proposed Changes" paragraphs pack 4-9 functions each
* **Raw:** S9-M6
* **Fix:** one bullet per function or README section in items 5, 8, 10, 12, 13 and 19, so an implementer can tick them off.

---

## Nit clusters

* **R2-N1. Secrets and redaction** (CD-N3, IR-N5, CD-N14): trim the newline from `security -w`, treat empty as missing, redact base64(`user:token`), call `/usr/bin/security` by absolute path, and split the test-26 redaction case into `UserError` (expect `[redacted]`) and plain `Error` (stderr shows `[redacted]`).
* **R2-N2. `check` CLI** (IR-N6, CD-N4, S9-N15, S9-N16): exit code when a ping fails, the line format, an unknown `--profile` exits 1, `[--config <path>] [--profile <name>]`, and log the missing Keychain entry *or* env name.
* **R2-N3. Model-facing text and server metadata** (IR-N9, CD-N1): the exact `instructions` string and tool and argument descriptions (`expectedVersion` = "the `version` from your last fetch"), require at least one profile (`z.enum([])` is invalid), and give `package.json` a `version` for `McpServer`.
* **R2-N4. `normaliseUrls` regex** (CD-N5): use `[^\s)"'>?]+` in the first group so a URL with two `?` loses its whole query. Spike-confirmed edge case.
* **R2-N5. Notion details** (CD-N6, CD-N7, CD-N8, IR-N15): return PATCH `warnings` to the model; the final 429 after the SDK's retries maps to the same `UserError` as Confluence; say whether to limit the SDK's retries (it can wait up to 60 s per retry); use the SDK's `request` method if `comments.create` types lack `markdown`.
* **R2-N6. Confluence `probe`** (CD-N11, S9-N11): nothing calls it in release 1. Drop it from the Confluence adapter or state its outcomes like Notion's.
* **R2-N7. Wording and precision** (S9-N1 to N10, N12 to N14, N17, N19 to N25; IR-N7, IR-N11, IR-N14): the version claim and pointer sentence; `.gitignore` overclaim; "strict" schema; the `base_url` rationale repeated three times; Notion id wording ("of the path"); `assertWritable` behaviour; undefined `<home>`; `{id}` vs `<id>`; define the "page changed" refusal text once; numbered handler steps; the allowlist refusal names allowed parents (CUJ 2); measurable `nextOffset` test; the `list_sources` exception in test 26; unit vs integration labels; the E2E precondition that `sources.yaml` is filled; extra test assertions (CUJ 3 version, audit file modes, `spaceId` lookup, `addComment`, Notion `probe` false cases).
* **R2-N8. Status after build** (S9-N18, IR-N13): "Implemented", not "Approved", and any deviation needs the author's sign-off.

## Settled (not reopened)

* **CD-M3**: widen Confluence `hasMacros` to `/<(ac|ri):/`. Settled by the author's decision to keep Confluence behaviour as it is (2026-11-28). The residual risk of images, links and inline-comment anchors being lost on a Confluence `replace` is accepted.

**Not verifiable here:** npm versions (the spike used marked 15, the plan pins ^18), TypeScript 7's `tsc`, MCP SDK with zod 4, `@notionhq/client` constructor option names and error classes, Confluence v2 bodies, the children endpoint name, the 409 behaviour, and Claude Code `permissions.ask` precedence.
