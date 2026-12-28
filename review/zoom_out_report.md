# Goldfish Review Report: Stage 5, Initial Zoom Out

**Target:** `docs/designs/documentation-aggregator.md` (lines 1-1126, full file)
**Context:** 17 local copies of the design's cited sources in `review/context/` (fetched 2026-11-28)
**Dispatch:** direct. The synthesizer has no subagent tool in this harness, so the main context spawned both reviewers and compiled this report.

## Reviewer Status

| Reviewer | Status | Blocker | Major | Nit |
| --- | --- | --- | --- | --- |
| `egm-zoom-out` | completed | 1 | 7 | 7 |
| `egm-inventive-catalyst` | completed | 0 | 4 | 2 |

Overlap between the two lenses is marked with "Also raised by". Deduplication across all stages happens in `consolidated_review_report.md`.

---

## Zoom Out findings (`egm-zoom-out`)

Context sufficiency passes (lines 9-70). The repo has no code, so reuse findings concern libraries and vendor features only.

### B1. The Notion search decision waits for a gate that runs after most of the build, and the design expects that gate to fail. Severity: Blocker
* **Affected Scope:** lines 122-125, 203, 538-553, 699, 723, 1085-1095, 1097-1108
* **Discrepancy:** Problem 3 (lines 48-50) is the main reason Notion needs custom work. The design picks title-only REST search and calls a local index "likely, not hypothetical" (124-125). Phase 0 decides this, but it is build step 4. By then the core, both adapters (including "read and write methods", 1100-1101), refs, policy, federation, read tools, server and CLI already exist. The Changes table (723) calls Phase 0 "a gate before the write tools", but it only gates item 17. The measurement itself needs two HTTP calls and the 20-question file.
* **Recommendation:** Make Phase 0 build step 1, as a throwaway script or as item 20 plus the two adapters' `search` methods. Record the outcome in the Decisions table (196-203) before building anything else: (a) search is good enough, so delete 538-553 and item 31; (b) an index is needed, so design it as a release-1 component; or (c) use hosted Notion search (Alternative B), re-costed per M1. In the same step, measure what the owner-created MCP token can reach, since that unknown is the stated reason for rejecting B (583-586).

### M1. The tool-count argument in Problem 1 and Alternatives A/B overstates the cost, according to the design's own sources. Severity: Major
* **Affected Scope:** lines 20-21, 39-43, 565-566, 576-589
* **Discrepancy:** The design says the hosted Notion server "lists 18 or more tools". Context 13 (lines 31, 186-198) says workspace-owned connections "expose only the tools an admin selected", for example `notion-search` and `notion-fetch`. Context 12 (414-424) says MCP tokens exist on Business/Enterprise for workspace owners, which is the author's situation (20-21). Context 15 (59-65) says Rovo now has "a small set of primary tools" plus `discover`. The rejections may still hold (federated search, per-source write policy, Rovo credits, admin enablement), but they rest on inflated numbers.
* **Recommendation:** Restate Problem 1 and the A/B cons for a workspace-owned connection with a selected tool list (about 2-5 Notion tools per workspace). Verify in Phase 0 that an MCP token produces such a connection.

### M2. A Postgres index with per-profile schemas, roles, pools and secrets is heavier than a one-user laptop tool needs. Severity: Major
* **Affected Scope:** lines 122-123, 203, 517-518, 538-553, 720, 1085-1095
* **Also raised by:** `egm-inventive-catalyst` Finding 6
* **Discrepancy:** Postgres adds a server, per-profile schema, role, pool and Keychain connection string, a migration and the `pg` dependency, all for one user on one machine. The original plan's SQLite index, one file per profile (720), gives the same isolation through file boundaries. The switch is recorded as "Author, 2026-11-28" with no reason. Separately, the sync (548-550) and the Notion root `browse` (880-882) use Notion search as a page inventory, which context 01 line 11 warns against.
* **Recommendation:** Use SQLite full-text search, one file per profile, or record the requirement only Postgres meets. Build the Notion inventory by walking from configured root pages, not from search.

### M3. Pinning `Notion-Version` does not protect the Markdown format. Severity: Major
* **Affected Scope:** lines 426-429, 481-482, 495-496, 704, 874-886
* **Also raised by:** `egm-inventive-catalyst` (observation outside its lens)
* **Discrepancy:** The Markdown read, create and update calls never set `markdown_version`, so they get v1. Context 04 (33-40): v1 is deprecated, and Notion will "retire `v1` on every Notion-Version about three months after" the next version ships. Risk row 704 ("Notion-Version pinned") therefore does not cover this, and every Notion read and write breaks when v1 is retired.
* **Recommendation:** Send `markdown_version: "v2"` on every call that sends or returns Markdown (on comments, only together with `markdown`, context 04 lines 49-51). Fix row 704. Add a test that the parameter is sent, and write golden tests against v2.

### M4. The Notion version hash will likely refuse updates on unchanged pages that contain files or images. Severity: Major
* **Affected Scope:** lines 318, 490-499, 702, 879-880, 1059-1061
* **Discrepancy:** The version is `last_edited_time` plus a SHA-256 of the page Markdown. Context 04 (121, 246) says file and image URLs in that Markdown are pre-signed and expire, so they likely differ between the `fetch` read and the pre-write re-read. Every `update_page` on such a page would then be refused as "changed". Test 28 uses a fake `fetch` and cannot catch this. The reviewer inferred the churn from the docs and did not observe it.
* **Recommendation:** Strip query strings from signed URLs before hashing. Verify on a real page with an image in Phase 0. Consider Notion's native `update_content` (context 04, 352-393), which fails when `old_str` no longer matches. See also `egm-inventive-catalyst` Finding 2.

### M5. The rate-limit layer duplicates and conflicts with the Notion SDK's own retry, and the fixed spacing is premature. Severity: Major
* **Affected Scope:** lines 214, 241, 524-533, 703, 839-846, 875-876, 1062-1063
* **Also raised by:** `egm-inventive-catalyst` Finding 5
* **Discrepancy:** Context 02 (65): `@notionhq/client` already retries 429 and 529, honours `Retry-After` (capped at 60 s by default) and backs off with jitter. `withRetry429` adds a second loop around it, so "retried once, capped at 10 s" and test 28 cannot hold unless SDK retries are off. Fixed queues at 120, 350 and 100 ms guard a 600-per-minute limit (context 02, 23) against one interactive user.
* **Recommendation:** For Notion, rely on the SDK retry (configure its limits) and drop the queue and wrapper. Keep one small 429/`Retry-After` retry in the Confluence adapter, which has no SDK. Add spacing only if real 429s appear. Update test 28.

### M6. `browse` and `query` have no user journey, and `query`'s space restriction can be bypassed. Severity: Major
* **Affected Scope:** lines 74-78, 305, 352-353, 371-372, 380, 443-449, 880-883, 902-903; CUJs 138-190
* **Discrepancy:** No CUJ uses either tool, and the instructions text (380) tells the model to search first. Together they add `database`/`space` kinds, cursors, raw Notion filter JSON, raw CQL and a root listing built from a 200-page search. Lines 448-449 claim "a query cannot leave the configured spaces" by appending `AND space IN (...)` to model-written CQL (902-903). Without parentheses, a top-level `OR` in the model's CQL escapes that clause, and an `ORDER BY` makes the appended clause invalid. (CQL precedence was not checked against an Atlassian page.)
* **Recommendation:** Ship six tools in release 1 (`list_sources`, `search`, `fetch`, `create_page`, `update_page`, `add_comment`). Notion Markdown already lists child pages as `<page url=...>` (context 04, 113), so `fetch` covers basic navigation. If `query` stays, build `(<model CQL>) AND space IN (...)`, reject `ORDER BY`, and test with an `OR` clause.

### M7. Problem 4 (customer content mixing) is a stated root problem, but only per-call routing is controlled. Severity: Major
* **Affected Scope:** lines 51-54, 63-70, 79-85, 133-136, 232, 377-381, 519-522, 687-689, 700
* **Also raised by:** `egm-inventive-catalyst` Finding 1
* **Discrepancy:** A required `profile` stops a call touching other profiles. It does not stop the model carrying A's material into B, which is the case Problem 4 describes. The design accepts this (69-70) and leaves the only targeted control open (133-136).
  * The fallback, the client approval prompt (687), depends on tool annotations, which OWASP calls "hints, not enforcement" (context 11, 71). Both clients let a user always-allow a tool, after which no prompt appears.
  * A `search` under the wrong profile sends up to 200 characters of A's text to B's backend with no prompt and no audit line ("Data Exfiltration via Legitimate Channels", context 11, 39). Threat row 688 misses this.
  * Line 232 says each client starts one process, so in Claude Desktop one process serves every conversation. A guard keyed on "the same session" cannot tell one cross-customer conversation from two separate ones.
* **Recommendation:** Settle the open question before approval. The cheapest form: a write to a profile other than the last one read requires an explicit `crossProfile: true` argument, visible in the approval prompt and the audit log. Decide how that behaves with the shared Desktop process. Add content-free audit lines for reads, or state that reads are unaudited. Reword Goals 79-85: the per-call boundary guarantees routing, not confidentiality.

### N1. The fetch cache is premature. Severity: Nit
* **Affected Scope:** lines 214, 241, 441-442, 703, 846, 951
* **Recommendation:** Drop it, unless it exists to keep `offset`/`nextOffset` chunks consistent. If so, say that at 441. See `egm-inventive-catalyst` Finding 3 for a correctness bug in it.

### N2. The diagrams do not match the plan. Severity: Nit
* **Affected Scope:** lines 207-230, 459-472
* **Discrepancy:** The component diagram routes every call through Federation and a separate Limits layer. In the plan, Federation serves only `search` (934-942) and the queues live inside each adapter (875-876, 894). The write diagram returns refusals with no audit line, but item 17 (962) audits refusals.

### N3. Procedures appear in two places. Severity: Nit
* **Affected Scope:** 484-499 vs 885-886 and 904-907; 403-419 vs 937-942; 410-411 vs 896
* **Recommendation:** Keep procedures in the Implementation Plan and the Technical Plan at interface and data-flow level, so the two copies cannot drift.

### N4. A Confluence host can be shared across profiles. Severity: Nit
* **Affected Scope:** lines 287, 292-294, 330-331
* **Discrepancy:** Validation rejects one source in two profiles, but not two sources with the same `base_url`. Ref resolution matches by host only, and `spaces` applies only to search and query.
* **Recommendation:** Add a "one Confluence host per profile" rule, or apply `spaces` when resolving refs.

### N5. `env:` tokens undercut "no secrets on disk". Severity: Nit
* **Affected Scope:** lines 104-105, 277, 297-298
* **Discrepancy:** An `env:` token placed in the Claude Desktop config lands in a plain-text file, and the plan has no CI.
* **Recommendation:** Limit `env:` to tests, or state the exception in the goal.

### N6. Sources and claims need correcting. Severity: Nit
* **Affected Scope:** lines 704, 731, 749
* **Discrepancy:** The line 731 link returns 404 (cite the historical changelog entry of 28 June 2021 instead). Row 704 says Atlassian staff stated no deprecation plan "until a v2 equivalent exists". The thread (context 09, line 9) only says "There are no plans to deprecate this endpoint", and does not show the poster is staff. Line 749 cites a multi-workspace Notion server that the design never evaluates.
* **Recommendation:** Fix the link, reword row 704, and evaluate or remove the line 749 citation.

### N7. "No deletes" depends on a Notion default. Severity: Nit
* **Affected Scope:** lines 114-115
* **Discrepancy:** `replace_content` deletes child pages only if `allow_deleting_content: true` is set (context 04, 552-567).
* **Recommendation:** State that the adapter never sets it, and add a test.

**Not checked by this reviewer:** npm versions (777-781, 1094), CQL operator precedence, signed-URL churn (inferred, not observed).

---

## Inventive Catalyst findings (`egm-inventive-catalyst`)

Not a "no false compromise" result. The reviewer examined the single process versus Alternatives D and E (607-635) and does **not** flag it: per-profile processes behind a router would restore OS-level token separation, but the model would still pick the profile, so the accepted risk (63-70) would not shrink.

### F1. Cross-profile writes: "accept the risk" versus "a guard that blocks deliberate work" is a false binary. Severity: Major
* **Affected Scope:** lines 63-70, 133-136, 519-522, 688, 700, 753-754
* **Also raised by:** `egm-zoom-out` M7
* **False compromise:** The design accepts that page text from customer A can steer a write into customer B (69-70), or adds a guard that "would get in the way of deliberate cross-customer work" (135-136). The remaining control, the approval prompt, is weaker than assumed. Users can always-allow a tool, and the README safety rules (1011-1013) do not warn against it (OWASP: "Never auto-approve tool calls, especially in multi-server setups", context 11, 95). The guard keys on "the same session" (134), which the server cannot see: MCP 2026-07-28 "has no protocol-level sessions" (context 10, 527-528).
* **Proposed resolution (Blessing in Disguise):** Make the cross-profile signal a confirmation step.
  1. Record, process-wide, the last profile whose content came back from a read tool, with a timestamp.
  2. Refuse a write to profile B within T minutes (for example 15) of reading A, unless the call carries `cross_profile_ack: "<A>"`. The refusal tells the model to ask the user, and the argument then shows in the approval prompt.
  3. In the refusal and the audit line, flag text copied word for word from other profiles' cached content (for example a run of 12 or more identical words), naming the source page.
  4. If both clients support MCP elicitation under 2026-07-28 (not verified), confirm that way so the model cannot supply the ack itself.
  5. Add to the README safety rules: never "always allow" `create_page`, `update_page` or `add_comment`.
* **Secondary liabilities:** False positives across Desktop conversations (the window limits them). An injected model can still supply the ack, so this makes the prompt easier to read without blocking the write. The overlap check misses paraphrase and only sees cached content. State is lost on restart. One more refusal path to test.

### F2. `update_page` offers only `append` and `replace`, so every fix rewrites the whole page. Severity: Major
* **Affected Scope:** lines 374, 484-499, 602-605, 702, 856-857
* **False compromise:** Whole-page rewrites carry three accepted costs:
  * **(a) Notion lost update.** The window between re-read and `replace_content` is "accepted" (496-499). Line 702 calls it milliseconds, but it includes at least one 120 ms queue gap (527) plus the PATCH round trip.
  * **(b) Partial reads.** `fetch` returns at most 20,000 characters (370, 435-437). Nothing stops a `replace` built from the first chunk only. The version matches, the write succeeds, and the rest of the page is deleted.
  * **(c) Confluence guard too narrow.** It checks only `<ac:structured-macro` and `<ac:layout` (486-487, 856-857). Storage format also has `<ac:link>` (page links, mentions), `<ac:image>`, `<ac:task-list>`, `<ac:emoticon>` and `<ri:*>`. Turndown has no rules for these, so they pass the guard and are deleted by `replace`.

  Alternative C was rejected partly on the strength of these guards (603-605). Notion's `update_content` (`old_str`/`new_str`, context 04, 84 and 352-393) fails with `validation_error` when the target text has changed, and leaves edits elsewhere untouched.
* **Proposed resolution (Segmentation):** Add an `edit` mode (`old_str`, `new_str`) to `update_page`, which keeps eight tools. Notion: map to `update_content`, one edit per request, keep the version pre-check, and treat `no_match` or `indentation_mismatch` as a conflict. Confluence: apply the edit to the Markdown, convert back, and `PUT` with version + 1. Allow `replace` only after the server has served the final chunk of that `ref@version`, and on Confluence only when the body holds no `<ac:` or `<ri:` element at all (a namespace check replacing the two-tag blocklist). Update the instructions text and add tests for each refusal.
* **Secondary liabilities:** One more mode to misuse. Notion applies the matching edits of a partially failing request, so send one edit per request. Matching is case- and indentation-sensitive. Confluence `edit` still round-trips through turndown and marked. More Confluence pages become append-only. The full-read set is lost on restart, which fails safe.

### F3. The fetch cache makes CUJ 3's recovery loop fail for up to 5 minutes. Severity: Major
* **Affected Scope:** lines 163-169, 441-442, 951, 960-963
* **False compromise:** The cache trades freshness for rate budget, and its only invalidation is "any write to a ref" (442). A refused update is not a write. In `write.ts` the cache delete runs after the adapter call (960-962), and a version refusal is thrown inside the adapter (904-907), so on refusal the delete never runs. CUJ 3 tells Claude to "fetch it again" (169). Within 5 minutes that fetch returns cached version 7, the next update is refused again, and this repeats until the entry expires.
* **Proposed resolution:** Serve cache hits only for `offset > 0`, so chunks share one snapshot. Always read fresh at `offset 0` and refresh the cache. On a version refusal, evict the ref in a `finally` and return the current version. Add a test: a refusal followed by a fetch returns the new version.
* **Secondary liabilities:** More backend calls when pages are re-read from the start, still far below 600 per minute for one user. Later chunks can come from a snapshot up to 5 minutes old, but the version in each chunk header lets the model notice.

### F4. Alternative B is rejected as "content search versus least access", but `probe()` removes that conflict. Severity: Major
* **Affected Scope:** lines 48-50, 122-125, 200, 576-589, 699, 1085-1095
* **Also raised by:** `egm-zoom-out` B1 and M1
* **False compromise:** B is rejected because the owner token "may cover the whole workspace" (583-586). The fallback is a Postgres server, a sync job and a local copy of every customer's content (538-553), which the design itself calls likely (125). Content search and least access only conflict where results reach the model, and the design already has a guard for that point: `probe(id)` (357).
* **Proposed resolution (Intermediary with a filter):** Use hosted `notion-search` only to find candidates, through a workspace-owned MCP connection limited to `notion-search` (context 13, 186-198; context 12, 414-424). Call it from the Notion adapter with the MCP SDK client already in the dependencies (777). Drop every hit the REST integration's `probe` does not confirm, and cache probe results. Report a content search mode in coverage and fall back to title search on failure. Measure this as a third option in Phase 0 (1104), so the Postgres decision rests on a comparison.
* **Secondary liabilities:** A second, wider credential per workspace, though one that exposes search results, not page bodies, while the tool list is limited. The server process (not the model) sees titles and snippets of unshared pages before filtering. Depends on hosted behaviour that varies by plan. Each uncached probe adds about 120 ms. Hosted rate limits and AI-credit costs are unchecked. It reopens an author decision (200).

### F5. A 429 is handled per call while the queue keeps sending. Severity: Nit
* **Affected Scope:** lines 241, 526-536, 842-846, 874-876, 1062-1063
* **Also raised by:** `egm-zoom-out` M5
* **False compromise:** One retry with `Retry-After` capped at 10 s (532-533) collides with Notion's `Retry-After` of up to 60 s, and with workspace-level limits shared with the customer's other integrations (context 02, 26, 32). Notion asks clients to "pause new requests" (58) and to treat 529 like 429 (52). The SDK's own retry (65) makes two layers, and one SDK wait can hold the serial queue for a minute.
* **Proposed resolution:** On 429 or 529, pause the whole source queue until `Retry-After`. If that passes the caller's deadline, fail at once with coverage status `rate_limited` and the wait. Disable the SDK's built-in retry (option name in 5.x not checked). Make queued calls honour the caller's `AbortSignal`. Optionally replace the fixed 120 ms gap with a 600-per-minute token bucket.
* **Secondary liabilities:** Shared pause state per source. Calls fail fast while throttled. One more coverage status.

### F6. Postgres roles per profile add no separation the design does not already have. Severity: Nit
* **Affected Scope:** lines 517-518, 538-553, 720, 1085-1095
* **Also raised by:** `egm-zoom-out` M2
* **False compromise:** Every connection string sits in the same process as every token (519-520), so roles only protect against picking the wrong pool, which the adapter registry already prevents (251-253).
* **Proposed resolution:** One SQLite FTS5 file per profile, opened only under that profile's registry entry (the original plan, 720). If Postgres stays, drop the claim at 517-518 and state why Postgres was chosen.
* **Secondary liabilities:** Needs `node:sqlite` (FTS5 support on Node 22 unchecked) or a native package, which conflicts with "No other packages" (781). FTS5 bm25 ranking differs from `ts_rank`, so Phase 0 should measure the chosen engine.

### Observations outside the contradiction lens
* **Markdown version (428, 704, 875):** same as `egm-zoom-out` M3.
* **Root `browse` (880-882):** an empty-query search capped at 200 pages. Notion warns against search as an inventory (context 01, 11) and can return `request_status: incomplete` (260-272). Pages past the cap appear as roots with no warning. The honest-coverage rule (86-89) should apply to `browse` too.

**Not verified by this reviewer:** elicitation support in both clients under 2026-07-28, the retry option name in `@notionhq/client` 5.x, FTS5 in `node:sqlite`, and that Claude Desktop runs one process for all conversations (inferred from line 232).
