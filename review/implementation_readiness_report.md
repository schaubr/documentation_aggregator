# Goldfish Review Report: Stage 9, Implementation Readiness Test

**Target:** `docs/designs/documentation-aggregator.md` (DetailedRange, lines 762-1126)
**Context:** 17 local copies of the design's cited sources in `review/context/`
**Standards:** `egm-implementation-readiness` and `egm-codebase-details` used `implementation-readiness-standard`; `egm-style` had none.
**Dispatch:** direct, single pass. The repo has no code, so `egm-codebase-details` checked APIs, libraries and reuse against the vendor docs.

## Reviewer Status

| Reviewer | Status | Blocker | Major | Nit |
| --- | --- | --- | --- | --- |
| `egm-implementation-readiness` (IR) | completed | 4 | 19 | 17 |
| `egm-codebase-details` (CD) | completed | 1 | 18 | 22 |
| `egm-style` (S9) | completed | 0 | 13 | 18 |

**Verdict: not implementation-ready.** The plan breaks the Zero-Decision Rule in several places, and phase 3 does not compile on its own. After deduplication: **4 Blockers, 24 Majors, 8 Nit clusters.** Each finding lists its raw reviewer IDs (for example `IR-B1`, `CD-M7`, `S9-N12`) for traceability.

The main context spot-checked the load-bearing vendor claims against `review/context/` and confirmed them: the SDK's own 429/529 retry (02, line 65), pre-signed expiring file URLs (04, lines 121 and 246), the v1 Markdown deprecation (04, lines 36-40), and the default refusal to delete child pages (04, lines 552-556).

---

## Blockers

### R-B1. The Notion version hash changes on every read of a page with files or images
* **Raw:** IR-B1, CD-B1 (also Stage 5 Z-M4, Stage 7 D-M2)
* **Scope:** item 11 (879-880), 885-886; test 28 (1059-1061); algorithm at 490-495
* **Problem:** The version is `<last_edited_time>|sha256(markdown)[:16]`. Notion converts file links to pre-signed URLs that expire (context 04, 121 and 246), with the signature in the query string. So the re-read in `updatePage` very likely differs from what `fetch` returned on an unchanged page. Every `update_page` (append and replace) on a page with an image, file, PDF, video or audio block is refused permanently. Test 28 has no file blocks.
* **Fix:** Normalise before hashing: strip the query string from every URL (`(https?://[^\s)"'>]+)\?[^\s)"'>]*` → `$1`), and accept that a query-only change goes undetected. Add a test with two bodies that differ only in a signed URL. **Moot if `update_page` becomes append-only** (Stage 8 N-M1).

### R-B2. The Notion SDK already retries 429s, so the plan's retry rule and test 28 cannot both hold
* **Raw:** IR-B2, CD-M2, S9-M3 (also Z-M5, IC-F5, D-M6)
* **Scope:** item 8 (844-845), item 11 (874-876), test 28 (1062-1063); rule at 532-533
* **Problem:** `@notionhq/client` retries 429 and 529 on every method, waiting for `Retry-After` up to 60 s and retrying more than once (context 02, 65). Wrapping it in `withRetry429` makes two retry layers. That breaks "retried once, capped at 10 s", the 5-second search timeout, and test 28's "second 429 becomes an error". Capping the wait at 10 s when `Retry-After` is longer guarantees a second 429. Notion's workspace limit can exceed a minute (02, 32), and Atlassian's example is 1847 s (07, 620). How `withRetry429` reads the 429 (a thrown SDK error or a raw `Response`) is undefined, and 529 is not mentioned (02, 52).
* **Fix:** One retry owner per adapter. Notion: either SDK retries off plus `withRetry429`, or the SDK configured for one retry with a 10-second ceiling (option name not verifiable here). Confluence: `withRetry429` on GET and the version-guarded PUT only, with an explicit decision for the two POSTs (Atlassian: retry only idempotent calls, 07, 538). If `Retry-After` exceeds the cap or the time left, don't retry; throw a `UserError` naming the source and the wait.

### R-B3. Appending `AND space IN (...)` to model-written CQL does not keep queries inside the configured spaces
* **Raw:** IR-B3, CD-M7, S9-M6 (also Z-M6, C-M4, D-M4)
* **Scope:** item 12 (902-903), test 29 (1068-1069); claim at 446-449
* **Problem:** `type = page OR space = HR` + clause → `type = page OR (space = HR AND space IN (ARCH))` if AND binds tighter than OR (likely; CQL precedence is not in the context), which returns every space. A trailing `ORDER BY` becomes invalid.
* **Fix:** `(<user cql>) AND space IN ("ARCH","EA")`. Reject `ORDER BY`, or split it off and re-append it. Add `OR` and `ORDER BY` cases to test 29. **Moot if `query` leaves release 1** (Z-M6).

### R-B4. The Notion link-probe cache key is unspecified; keyed on page id alone, it breaks the profile boundary
* **Raw:** IR-B4, S9-M8 (also C-N7)
* **Scope:** item 13 (918-919), test 25 (1035-1037); design 336-337; CUJ 4 (171-179)
* **Problem:** If "caches the winner" maps page id → source and returns hits directly, a URL resolved under `customer-a` and later passed under `customer-b` goes to `notion-a`, and customer B's call reads customer A's page. Test 25 only covers an empty cache.
* **Fix:** Key on `(profile, pageId)`, or accept a hit only if the cached source belongs to the named profile. Add a test: resolve under A, then the same URL under B, expect a refusal and no call to A's adapter. Simplest: **drop the probe cache**, since one GET per Notion source costs nothing for one user (Stage 8).

---

## Majors

### R-M1. Phases 2 and 3 do not build on their own
* **Raw:** IR-M1, CD-M15, S9-N16
* **Scope:** build order 1099-1108; item 18 (968-970); item 13 (913)
* **Problem:** Item 18 (phase 3) registers write tools from `src/tools/write.ts` (item 17, phase 5). Phase-2 adapters need `formatRef` from item 13 (phase 3). Test 24 sits in phase 3 though `config.ts` is phase 1, and step 5 says "audit log" though `audit` is item 14 (phase 3).
* **Fix:** Move item 13 to phase 1 and test 24 to step 1. In phase 3, `server.ts` registers read tools only; list item 18 again as Modify in phase 5. Add a phase-3 smoke test that lists five tools.

### R-M2. Chunking, caching and `truncated` contradict each other, and `chunk` can loop forever
* **Raw:** IR-M2, CD-M4, CD-M5, S9-N6 (also D-N4)
* **Scope:** interface 351; items 8, 9, 16, 17 (845-846, 857-858, 951-952, 961); `Doc` 318-319; design 428-441
* **Problem:** `Adapter.fetch(ref, {maxChars, offset})` returns a chunk, but the cache is keyed by ref, so a different `offset` gets the wrong cached chunk. `truncated` means both "Notion cut the page" and "more chunks follow". With no line break inside `maxChars`, `nextOffset === offset` and the model asks again forever. `offset` past the end is undefined. Nobody owns cache creation.
* **Fix:** Adapters return full Markdown (the hash needs it anyway). The tool layer caches the full `Doc` and chunks per request. Split the field into `sourceTruncated` and `nextOffset`. Cut hard at `maxChars` when there is no line break, and return a `UserError` for `offset >= length`. Add the edge cases to test 27.

### R-M3. The Notion Markdown version is never chosen
* **Raw:** IR-M3, CD-M1 (also Z-M3, D-M1)
* **Scope:** item 11 (874-886); risk row 704
* **Problem:** Without `markdown_version`, Notion uses deprecated v1. The next Notion-Version rejects v1 with a 400 (context 04, 36-40). Pinning `Notion-Version` does not protect against this. Switching later changes every content hash.
* **Fix:** `markdown_version: "v2"` on `retrieveMarkdown`, `updateMarkdown`, `pages.create` and `comments.create`. Use v2 fixtures and assert it in test 28. Fix row 704.

### R-M4. `base_url` ends in `/wiki`, and every Confluence path also starts with `/wiki`
* **Raw:** IR-M4
* **Scope:** item 5 (813-814), item 12 (894-908), config 284
* **Fix:** Define `base_url` as the site origin. Validation accepts an empty path, `/` or `/wiki` and strips a trailing `/wiki`. Add the case to test 24.

### R-M5. Confluence search returns blog posts that `fetch` cannot read
* **Raw:** IR-M5, CD-M8 (also C-N6, D-N6)
* **Scope:** item 12 (894-899), 913-915; design 409; `Kind` 305
* **Fix (smallest):** search `type = page` only. The alternative is a `blogpost` kind with v2 blog-post endpoints, a URL form and an explicit write rule.

### R-M6. Notion `browse` with no ref lists database rows and nested pages as top-level pages
* **Raw:** IR-M6, CD-M10, S9-N7 (200-cap part) (also IC-O2)
* **Scope:** item 11 (880-883)
* **Problem:** Pages with `data_source_id` parents (database rows) or `block_id` parents (inside toggles or columns) are never in the page list, so they all show up as roots. Notion says to omit `query` rather than send an empty one, that search is not an inventory (context 01, 11), and that responses can be `request_status: incomplete` (01, 260-271). The 200-page cap drops roots silently.
* **Fix:** A per-parent-type root rule (`workspace` = root; `page_id`/`data_source_id` = root only if not in the set; `block_id` = not a root). Omit `query` and the object filter. Report when the cap or `incomplete` is hit. **Moot if `browse` leaves release 1.**

### R-M7. `query` is not specified
* **Raw:** IR-M7, CD-M9, S9-M5 (also C-M5, D-N5)
* **Scope:** items 10-12 (867-868, 883-884, 902-903); tool table 372
* **Problem:** `QueryRequest` has no fields. `query` returns `nextCursor` but takes no `cursor`. `browse` returns database ids, while `dataSources.query` needs data source ids, and one database can hold several (context 14, 69-73). Row and non-page CQL result mapping to `Hit` is undefined, as is `fetch` on a database ref.
* **Fix:** A discriminated union `QueryRequest` plus a `cursor?` input. `databases.retrieve(id)`: one data source means query it; several means refuse and list them. Define the `Hit` mapping. `fetch` on a database ref refuses and points to `query`. **Moot if `query` leaves release 1.**

### R-M8. Confluence `browse` without a ref is ambiguous
* **Raw:** IR-M8, CD-M11, S9-M7
* **Scope:** item 12 (899-901); tool table 371
* **Problem:** Config holds space keys, but `/spaces/{id}/pages` needs numeric ids. "All spaces the token sees" could mean hundreds of calls. One cursor across spaces is undefined, the space-ref case is unhandled, and so is `browse` with neither `ref` nor `source`.
* **Fix:** Resolve keys once (`GET /wiki/api/v2/spaces?keys=...`). With no ref, return spaces as `space` hits. With a space ref, return `depth=root` pages. `source` is required when `ref` is omitted. **Moot if `browse` leaves release 1.**

### R-M9. Write-tool contracts do not match the interface or the Notion API
* **Raw:** IR-M9, CD-M6, S9-M9, CD-N2, CD-N12, IR-N8
* **Scope:** items 11, 12, 17 (884-887, 903-908, 959-963); interface 354-356; tool table 373-375
* **Problem:** Item 17 says every write returns ref, URL and new version, but `createPage` returns a `Ref` and `addComment` a comment id. Notion's `updateMarkdown` response has no `last_edited_time`, so the new version needs an unmentioned `pages.retrieve`. `replace_content` returns `validation_error` for child-page deletion, synced pages, oversized pages and unloaded content (04, 552-556, 597-601), and none of these are handled. The exact `insert_content`/`replace_content` bodies are not written out. The v2 `PUT` needs `id`, `status`, `title` and `body`. After a 409, CUJ 3 needs a re-read to report the current version.
* **Fix:** Exact return types per tool. After a Notion write, hash the response Markdown and `pages.retrieve` for the time. Never set `allow_deleting_content`, and map `validation_error` to a `UserError` carrying Notion's message. Write out the request bodies (`insert_content: {content, position: {type: "end"}}`, `replace_content: {new_str}`). Send the current title on PUT.

### R-M10. Error classification and audit outcomes are left to the implementer
* **Raw:** IR-M10, S9-N4, S9-N8 (refusal text), CD-N11, CD-N14, IR-N11
* **Scope:** items 4, 14, 17, 18 (803-806, 930-932, 961-962, 971-973); design 503-505, 534-536
* **Problem:** Nothing says which backend responses become a `UserError` (Notion 404/403/`validation_error`; Confluence 400 bad CQL, 404, 403). As written, a CQL typo or a missing page reaches the model as "Internal error", which it cannot act on. The wrapper can't know `<id>` for an arbitrary error. Audit "outcome and error code" has no defined values, and adapter errors aren't audited, though 503 promises one line per attempt. A Notion write can be saved and still return 503 (context 02, 213-239), and a generic error invites a duplicate append or create. `probe` errors (429, 5xx, timeout) would read as "outside profile". An unavailable source should name its missing Keychain entry, not say "outside profile".
* **Fix:** A status/`code` → `UserError` or internal-error table with message texts. A `SourceError {sourceId, code}`. Audit `outcome` ∈ `ok | refused | error` with an enumerated `code`, for every attempt. A write 503 becomes "may have been saved; fetch before retrying". Define the "page changed" refusal text once.

### R-M11. Storage-to-Markdown output is unspecified, and turndown drops code-macro bodies
* **Raw:** IR-M11, CD-M13
* **Scope:** item 9 (851-853); test 27 (1050-1052)
* **Problem:** The golden `.md` files become the spec, so the implementer would be writing it. Code macros keep their text in CDATA, which an HTML parser turns into a comment that turndown drops (general HTML behaviour, not in the context). `ac:link`/`ri:page`, `ac:image`, task lists, layouts and emoticons have no rules.
* **Fix:** Give the exact Markdown per macro and element. Turn CDATA into escaped text before turndown. Add link and task-list fixtures.

### R-M12. Markdown-to-storage conversion passes raw HTML and misses void elements
* **Raw:** IR-M12, CD-N7, S9-M4
* **Scope:** item 9 (854-856); test 27 (1052-1053)
* **Problem:** `marked` passes raw HTML through, so model-written Markdown, possibly steered by an injection, can put any tag, including `<ac:structured-macro>`, into a Confluence page. GFM task items render `<input>`, which is not in the self-closing list, so the output isn't valid XHTML.
* **Fix:** Escape raw HTML with a marked renderer override. Self-close every HTML void element (`area, base, br, col, embed, hr, img, input, link, meta, source, track, wbr`). Test both.

### R-M13. The 5-second search timeout may not fire, and cannot be tested with fake timers
* **Raw:** IR-M13, CD-M3, CD-N10, CD-N13, S9-N12 (signal guarantee)
* **Scope:** items 8, 10, 15 (842-845, 867, 937-939); test 26 (1043-1044)
* **Problem:** The plan doesn't say how the signal reaches the Notion SDK call (unverifiable here). `allSettled` waits for an adapter that ignores it. Queued calls can't be aborted. Vitest fake timers likely don't drive `AbortSignal.timeout`. Only search has any timeout; other calls can hang.
* **Fix:** Federation races each call against its own timer (`Promise.race` with an abort-driven rejection) and records `timeout` itself. Make `timeoutMs` injectable and test at 50 ms. Add a 30-second timeout to all other backend calls.

### R-M14. Profile-boundary enforcement and tests are incomplete
* **Raw:** IR-M14, S9-M13
* **Scope:** item 15 (937-942), item 16, tests 25, 26, 30; design 82, 403-404
* **Problem:** "Ids outside the profile are refused, not ignored" (403-404) is implemented and tested nowhere. Untested: a `source` argument from another profile in `browse`/`query`, and a Confluence URL whose host belongs to another profile. Line 82 claims "Verified by automated tests".
* **Fix:** Item 15 throws `UserError("Source <id> is not in profile <name>.")`. Add the three cases to tests 25, 26 and 30, or narrow line 82.

### R-M15. The Phase 0 gate measures the wrong thing and cannot fail
* **Raw:** IR-M15, CD-M17, S9-M10, S9-M11, S9-M12, CD-N22, IR-N12
* **Scope:** item 20 (988-994); build order 1104-1106; verification 1121-1122
* **Problem:** Expected URLs are compared as strings, but one page has many URL forms, so recall is undercounted and item 31 can be triggered for the wrong reason. Per-source recall has no denominator, and no rule assigns an expected URL to a source. "Item 31 is scheduled" doesn't say whether it comes before writes. "Reaches 16 of 20 ... or triggers item 31" passes whatever happens. The eval prints a mean only, so the 6-second goal goes unverified. Whether adapters fetch 25 per source or `limit` is undefined, so eval at limit 5 may measure a different pipeline.
* **Fix:** Compare `(source, page id)` via `notionIdFromUrl`/`confluenceIdFromUrl`, and assign sources with `resolveTarget`. Define per-source recall. Validate the eval YAML with zod. "If any profile finds fewer than 16 of 20, build the fallback before step 5 and re-run." Print max and mean latency, and add "no search over 6 s" to verification. Fix the per-source fetch size at 25.

### R-M16. The text the model sees is not written
* **Raw:** IR-M16
* **Scope:** items 16-18 (947-950, 957-959, 968-969); design 377-381
* **Fix:** Put the exact `instructions` string and a one-line description for every tool and parameter (especially `profile`, `mode`, `expectedVersion`) in the plan. The design's safety depends on the model picking the right profile.

### R-M17. Tests, coverage gate and type-checking don't line up
* **Raw:** IR-M17, CD-N16, CD-N17, S9-N2, S9-N17, IR-N14
* **Scope:** item 1 (774-776), item 2 (788), tests 1022-1083, verification 1112-1122
* **Problem:** No `vitest.config.ts`, so nothing enforces 85%. `secrets.ts`, `limits.ts`, `policy.ts` and `log.ts` have no tests, so 85% on `src/core/` is unlikely without unlisted files. Tests are outside `rootDir`, so `typecheck` never checks them. The fixture glob isn't allowed by the standard. Item 30 is called both a unit and an integration test. The CUJ runs have no pass condition.
* **Fix:** Add `vitest.config.ts` with v8, include paths and `thresholds.lines: 85`. Add `test/secrets.test.ts`, `test/limits.test.ts` and `test/policy.test.ts` with named cases. Add `tsconfig.test.json`. List the fixtures by name. "Each CUJ's Then clause holds."

### R-M18. Redaction covers less than promised, and its test cannot fail
* **Raw:** IR-M18, S9-M2, CD-N6, IR-N3
* **Scope:** item 6 (825-830), item 18, test 30 (1082-1083); design 104-105, 534-536, 664-665
* **Problem:** Redaction runs only in the logger and the error path, but the design promises no token in any tool result. Test 30 puts a token in a non-`UserError`, which becomes "Internal error" anyway, so the test can't fail. The Basic-auth base64(`user:token`) form isn't redacted. `security ... -w` output ends in a newline (general knowledge). An empty secret would make `redact` corrupt every string.
* **Fix:** The server.ts wrapper redacts every result. Register the base64 form. Trim the newline and reject empty secrets. Test both a `UserError` containing the token (expect `[redacted]`) and a non-`UserError` (expect `[redacted]` on captured stderr).

### R-M19. Item 31 (the index) is a sketch, though the design calls it likely
* **Raw:** IR-M19, CD-M16 (b), S9-N15
* **Scope:** item 31 (1085-1095); design 538-553
* **Problem:** The columns, key, text-search config, grant SQL, last-sync storage, deletions and coverage source id are open. CQL `lastmodified` uses the user's time zone (context 06, 1032-1039). The Modify list misses `src/index.ts`, `federation.ts`, `sources.example.yaml` and `README.md`. Per-profile parameterisation of the SQL is unstated, and `src/index/` collides with `src/index.ts`.
* **Fix:** Specify item 31 in full, or move it to its own reviewed plan. (Stages 5 and 8 recommend replacing it with the probe-filtered Alternative B.)

### R-M20. `hasMacros` misses content that a Markdown replace destroys
* **Raw:** CD-M12 (also IC-F2, D-M5)
* **Scope:** item 9 (856-857), item 12 (905-906), test 29 (1071)
* **Fix:** `/<(ac|ri):/.test(xhtml)`. Add image and inline-comment-marker fixtures. **Moot if `update_page` becomes append-only.**

### R-M21. Structured output bypasses the untrusted-content markers, and the markers can be forged
* **Raw:** CD-M14, CD-N8, IR-N5, S9 security notes (also Stage 8 N-M2, D-N1)
* **Scope:** items 9, 16 (859-861, 951-952); `Hit.snippet` 310; design 438-440, 687
* **Problem:** `Doc.markdown` repeats the content without markers. A client passing `structuredContent` to the model skips the control (unverified which channel each client uses), and the page is sent twice. Search snippets are page text without markers. A literal `END UNTRUSTED CONTENT` line closes the block early, and the plan's markers don't name profile and source as the design says.
* **Fix:** No output schema on `fetch` (one marked text block), or put the wrapped text in `Doc.markdown`. Wrap or drop snippets. Add `crypto.randomUUID()` to both marker lines, and put profile, source, `offset`, `nextOffset` and `truncated` in the header.

### R-M22. Scoped Atlassian API tokens may need the `api.atlassian.com` gateway (unverified)
* **Raw:** CD-M18 (also Stage 6 note)
* **Scope:** config 284; item 12 (893-894); item 13 (916-917); README 1007
* **Fix:** Confirm before phase 2 (`check` shows it on the first run). If true, config takes `site_url` (for link matching) plus `cloud_id`, and the adapter calls the gateway. If false, drop "scoped" from 1007.

### R-M23. `package-lock.json` is missing from the file list
* **Raw:** CD-M16 (a)
* **Fix:** The README uses `npm ci`, which needs a committed lockfile. Add it as Create in item 1, and Modify in item 31.

### R-M24. The stdout rule contradicts `check` and `eval`
* **Raw:** S9-M1, IR-N4
* **Fix:** "While `serve` runs, only the MCP transport writes to stdout. `check` and `eval` print their reports to stdout."

---

## Nit clusters

* **R-N1. Config schema details** (IR-N1, IR-N2, CD-N21, S9-N5): profile `label` used but not in the schema; mark optional fields (`create_allowlist` default `[]`); require at least one profile and one source per profile (`z.enum([])` throws); "exactly one" vs "only one" profile per source; "a zod schema that rejects unknown keys"; test 24 misses the zero-profile and duplicate-id cases.
* **R-N2. Notion adapter details** (CD-N1, CD-N3, CD-N4, CD-N15, IR-N6, IR-N7, IR-N15, IR-N17, S9-N7, S9-N10): read titles from the `type: title` property and skip partial results; pass `properties.title` on create; comments via `markdown` with v2 (2,000-char rich-text limit); README lists integration capabilities (`insert_content`, `insert_property`, comments); Notion host list and `?p=` peek URLs; take the 32-hex id from the last path segment (database URLs carry a view id in `?v=`); the two queues allow about 671/min against 600; `probe` wording.
* **R-N3. Confluence adapter details** (CD-N5, IR-N9, S9-N8): quote space keys (`space IN ("ARCH","EA")`; keys starting with a digit need it, 06, 1676-1787); `probe` is in the interface but missing here; `createPage` doesn't name `markdownToStorage`.
* **R-N4. Merge details** (CD-N9, S9-N12): top hits all score 1/61, so break ties by config order; dedupe on `ref`, not URL; `federatedSearch(profile, text, sources?, limit)` puts an optional parameter before a required one.
* **R-N5. CLI and setup** (IR-N13, IR-N16, CD-N18, CD-N19, CD-N20, S9-N13): one shared `buildRegistry(config)` (or make `eval` a subcommand); delete the unused `bin`; `check` exits non-zero on a failed ping; log the failed secret spec, not just "Keychain"; `[--config <path>]`, `[--profile <name>]`.
* **R-N6. Terminology and notation** (S9-N1, S9-N3, S9-N9, S9-N18): "current npm releases" is unbacked and `@types/node` is a deliberate pin; `.gitignore` "never lands in git" overclaims; `fetch` means three things (rename the HTTP one `httpFetch`); `<id>` vs `{id}`; `<account>` vs `<id>`; `src/index/` vs `src/index.ts`; long lines; "EGM" unexplained.
* **R-N7. Policy wording** (IR-N10, S9-N11): `assertWritable(source)` is a fragment; the `create_page` refusal must name the allowed parents (CUJ 2).
* **R-N8. Documentation items** (S9-N14): bullet the README contents; "where the audit log lives" isn't a safety rule; move "README links to this document" to item 22; "Implemented" rather than "Approved" after the build.

---

**Checked and consistent with the context** (CD): `search` with the page filter; `retrieveMarkdown`, `updateMarkdown`, `pages.create` with `markdown`; `insert_content`/`replace_content` names; `Notion-Version: 2026-03-11`; the 120/350 ms gaps against 600/min and 3/s; edit-time rounding; the v1 search endpoint; the CQL fields; Node 22 built-ins (`parseArgs`, `execFile` timeout, `AbortSignal.timeout`); `@notionhq/client` ^5.32.0 ≥ the required 5.29.0.

**Not verifiable here:** npm versions (notably `typescript ^7.0.2`, `marked ^18`, `vitest ^5`, MCP SDK with zod 4, `@types/pg` versioning); `@notionhq/client` option names (retry, timeout, signal); every Confluence v2 endpoint and PUT body (the context covers v1 search and CQL only); the Confluence children endpoint name; CQL operator precedence; whether signed URLs change between reads (strongly implied); fake timers and `AbortSignal.timeout`; how the MCP SDK reports input-validation failures.
