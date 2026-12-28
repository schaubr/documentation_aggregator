# Goldfish Review Report: Stage 6, Comprehension Test

**Target:** `docs/designs/documentation-aggregator.md`. FeatureRange lines 1-761, DetailedRange lines 762-1126.
**Context:** none. The reviewer read only the target file, to test whether it stands on its own. No document standard.

## Reviewer Status

| Reviewer | Status | Blocker | Major | Nit |
| --- | --- | --- | --- | --- |
| `egm-comprehension` | completed | 0 | 7 | 16 |

The paraphrase below is the reviewer's, verbatim. Compare it with the intent: a wrong paraphrase is itself a finding.

---

**What this proposes**

The plan is a new local MCP server written in TypeScript (Node 22, stdio). Claude Desktop and Claude Code each start one copy of it. It offers at most eight tools (`list_sources`, `search`, `fetch`, `browse`, `query`, `create_page`, `update_page`, `add_comment`) over two Notion workspaces and one Confluence Cloud site. Each backend instance is a "source" with its own token stored in the Keychain. Sources are grouped into per-customer "profiles" in `~/.kb-aggregator/sources.yaml`. Every call except `list_sources` must name a profile, and it can touch only that profile's sources. `search` queries every source in the profile at the same time (Notion title search, Confluence CQL text search), merges the results with reciprocal rank fusion and reports which sources answered. `fetch` returns Markdown wrapped in untrusted-content markers. Writes ship in the first release. New pages may be created only under allowlisted parents. Updates and comments may go on any page the token can edit. Updates are checked against a version, and every attempt is audited per profile. A Postgres full-text index per profile is built only if a search evaluation ("Phase 0") puts fewer than 16 of 20 expected pages in the top 5.

**How the existing system works, per this document**

The author works for several customers and today reaches their documentation from Claude through vendor MCP servers. These are Notion's hosted server (one workspace per connection, 18 or more tools) and Atlassian's Rovo server. So three backends mean three connections, many overlapping tools and no search across backends, plus a risk of mixing customers in one conversation. Notion's public REST search matches titles only; content search exists only in Notion's hosted MCP server. An earlier plan (formerly `docs/ARCHITECTURE.md`: Python/FastMCP, read-only first, one process per profile, SQLite index) is replaced by this document. Going by the file list, the repo has only a one-line README and no server code yet.

---

## Blocker

None. The reviewer could paraphrase every section.

## Major

### M1. "Phase 0", "first release" and the gate before writes are never defined where they are used. [FeatureRange + DetailedRange]
* **Affected Scope:** lines 92-93, 123-125, 203, 540, 699, 723, 755; 989-993, 1104-1107
* **What a reader cannot follow:**
  * The feature part uses "Phase 0" six times as if the reader already knows it. The only definition is build-order step 4 (line 1104). The name suggests a Phase 1, but the build order has steps, not phases; "five phases" belonged to the replaced plan (723).
  * **Which rule decides is unclear.** Lines 92-93 say the 16/20 target may change after Phase 0. Lines 1105-1106 use 16/20 as the trigger for building the index.
  * **Whether writes wait is unclear.** Lines 699 and 723 make Phase 0 a gate "before the write tools". Lines 21-22 and 98 promise writes in the first release and "from day one". Step 4 says only that item 31 "is scheduled", so a reader cannot tell whether step 5 (writes) waits for the index. "First release" is never tied to a build step.
  * **What is measured is unclear.** The eval's optional `query` field (989-991) lets the run use a hand-written query instead of the real question. With title-only Notion search, that choice decides the result. "Recall at 5 per source" (992) is not defined.
* **Fix:** Add a "Phase 0" paragraph in the Technical Plan: what it is and when it runs; who writes the 20 questions and expected URLs; whether `query` is the question verbatim or the query Claude would plausibly send; one decision rule (fixed 16/20, or a target to revisit, not both); whether write tools ship before, with or after item 31. Define "first release" as a build step. Consider renaming Phase 0 to "search evaluation gate".

### M2. The client's approval prompt carries the main safety claim, but how it behaves is assumed. [FeatureRange + DetailedRange]
* **Affected Scope:** lines 60-61, 67-70, 157-158, 189, 519-521, 603-605, 687, 700; 957-959, 1011-1012
* **What a reader cannot follow:** The document treats "each write is approved in the client" as given and accepts the wrong-profile risk on that basis (67-70, 700). It never says what makes Claude Desktop or Claude Code ask; whether `readOnlyHint` / `destructiveHint` cause or change prompting (687: "Write tools carry hints so the client asks for approval"); whether the prompt shows every argument; or whether the user can "always allow" a tool, which would remove the check for every later call, including calls to other profiles.
* **Fix:** Add a paragraph, "What client approval does and does not guarantee", stating per client when a prompt appears and what it shows, that annotations are hints the server cannot enforce, and that "always allow" removes the check. If the design depends on the user never always-allowing write tools, say so in the Threats table and the README safety rules (item 22).

### M3. The reach of reads and writes per backend is not stated, and `spaces` has an unclear meaning. [FeatureRange + DetailedRange]
* **Affected Scope:** lines 99-100, 119-121, 201, 287, 330-331, 446-449, 475-477, 602-605, 690; 893-908
* **What a reader cannot follow:** "Any page the source's token can edit" is the write boundary for `update_page` and `add_comment`, but its width per backend is never given. For Notion it is hinted at (pages shared with the integration, 339, 690, 1007). For Confluence there is only "Scoped Atlassian API tokens" plus Basic auth with `user` (894), and nothing says whether the token acts with that user's permissions across the whole site. `spaces` "limits search and query" (287) and the `browse` roots (900-901), but `fetch` by URL checks only the host (330-331) and the write path checks only profile and `read_write` (475-477). So the reader cannot tell whether `spaces` is a safety boundary or a search filter, or judge the risk accepted in Alternative C.
* **Fix:** Add a table: backend | what bounds reads | what bounds writes | what bounds create. State whether a Confluence `update_page` or `add_comment` can reach a page outside `spaces`. If it should not, add a space check to `resolveTarget` (item 13) and a test (item 29 or 30). If it can, say so in the Threats table.

### M4. The Confluence `query` guarantee does not follow from the mechanism described. [FeatureRange + DetailedRange]
* **Affected Scope:** lines 446-449; 902-903; 1068-1069
* **What a reader cannot follow:** Line 449 says "a query cannot leave the configured spaces", but line 902 *appends* `AND space IN (...)` to the caller's CQL. Without parentheses, an `OR` in the caller's CQL gets around the clause, and a trailing `ORDER BY` makes the appended clause invalid. Test 29 checks `buildCql` for `search` only.
* **Fix:** Specify `(<caller CQL>) AND space IN (...)` and say how `ORDER BY` is handled. Add a test to item 29 with an `OR` query naming another space.

### M5. Notion "database" and "data source" are used without being related, and `QueryRequest` is undefined. [FeatureRange + DetailedRange]
* **Affected Scope:** lines 305, 372, 443, 446-447, 528; 868, 883-884
* **What a reader cannot follow:** `Kind` has `"database"`, `browse` returns `child_database`, the `query` tool takes `database` (372), the API call is `POST /v1/data_sources/<id>/query` (447), and rate limits mention "data source queries" (528). A reader cannot tell what a data source is, how it relates to a database, whether the model passes a database ref from `browse` (and the server looks up the data source id) or a data source id from elsewhere, or what happens with more than one data source per database. `QueryRequest` (868) has no fields.
* **Fix:** Add one sentence, with a link, on Notion's database / data source split. State what `database` accepts and how it maps to a data source id. Define `QueryRequest` for both backends.

### M6. How the optional index joins search is unclear, and its prerequisites are missing. [FeatureRange + DetailedRange]
* **Affected Scope:** lines 122-125, 420-422, 538-553, 674-675; 802, 979-983, 1085-1095
* **Why it matters:** The document calls the index "likely, not hypothetical" (125).
* **What a reader cannot follow:**
  * **(a) Coverage.** Coverage is per `SourceId`, the index per profile. "Coverage reports `searchMode: "index"` for that source" (421-422): which source?
  * **(b) Title search.** Does live Notion title search keep running alongside the index, or does the index replace it?
  * **(c) Merge rule.** Does the index list count as a "source" for the guaranteed-best-hit rule (417-419)?
  * **(d) Types.** `Capabilities.searchMode` (802) has no `"index"` value.
  * **(e) Setup.** Where does Postgres run, which version, and who creates the schemas and roles?
  * **(f) Files.** Item 31 modifies only `package.json` and `config.ts`, but the index leg needs `federation.ts`, and `sync --profile` needs a subcommand in `src/index.ts`, which item 19 limits to `serve` and `check`.
* **Fix:** Add a paragraph on how index hits are attributed (by their `source` column, deduplicated by URL against live hits), whether title search keeps running, and how coverage reports the index. List Postgres as a local prerequisite with its install step. Add `src/core/federation.ts`, `src/index.ts` and `src/core/types.ts` to item 31's Modify list.

### M7. "Session" in the cross-profile write guard is undefined. [FeatureRange]
* **Affected Scope:** lines 133-136, 521-522, 753-754
* **Why it matters:** The guard is the only proposed follow-up to a High risk (700), defined as "the same session has just read another profile's content".
* **What a reader cannot follow:** Line 232 says each client starts one process, but not whether it lives for one conversation or for the whole Claude Desktop app across many. In the second case the server cannot see conversation boundaries, and the guard as worded would fire across unrelated chats.
* **Fix:** Define "session" as something the server can observe (process lifetime or MCP connection), say whether it equals one conversation in each client, and reword the open question, for example as a time window.

## Nit

* **N1. [FeatureRange]** Lines 77, 82. "Source" and "ref" are used before they are defined (they become clear only at 273, 306, 325). Define profile, source and ref in one sentence each in the Overview.
* **N2. [FeatureRange]** Line 202. "The Claude Desktop config warning" refers to the replaced plan and is explained only at 611-613. Add "(see Alternative D)".
* **N3. [Both]** Lines 368, 926 vs 269-271, 811-813. `list_sources` returns "every profile with its label" and `Registry` has `label`, but neither the YAML nor the schema has a profile label. Add it, or drop it from `list_sources`.
* **N4. [Both]** Lines 241, 526 vs 875-876. The text says "one request queue per source", but the Notion adapter has two. If independent, they allow about 500/min plus 171/min, roughly 671/min, above the cited 600/min, which contradicts 670-671. Say whether data source queries also pass through the 120 ms queue.
* **N5. [FeatureRange]** Lines 463-466. The write diagram sends refusals straight to Claude with no audit step, but 503 and 962 audit every attempt. Route refusals through the audit log in the diagram.
* **N6. [Both]** Lines 305, 409, 430, 899. Confluence search returns blogposts, but `Kind` has no blogpost and `fetch` uses `/pages/<id>`. `fetch` behaviour for a `database` or `space` ref is not stated. Add blogposts properly or drop them, and state `fetch` behaviour per kind.
* **N7. [Both]** Lines 330-337, 913-919. How `resolveTarget` tells a Notion URL from a Confluence URL (which hosts?) is not stated, and "caches the winner" does not say whether a cached id-to-source entry is re-checked against the named profile on a later call. List the Notion hosts, and key the cache on profile or re-check the cached source.
* **N8. [Both]** "Documentation Aggregator", `kb-aggregator` and `kb` name the same thing; "kb" is never expanded; MCP and CQL are never expanded (only linked under Sources); "EGM" (1126) is undefined. Tie the names together in the Overview and expand acronyms on first use.
* **N9. [FeatureRange]** Lines 196-203, 713-723. The decision tables credit "Author, while drafting", "Author, 2026-11-28" and "Design". Who "Design" is, and whether the author confirmed those rows, is unclear. Mark them, for example "proposed by the drafter, not yet confirmed by the author".
* **N10. [FeatureRange]** Lines 371, 699. "Item 31" and "source roots" point forward into the detailed plan without saying so. Write "(Detailed Implementation Plan, item 31)" and define roots in the Tools table.
* **N11. [FeatureRange]** Lines 20, 35, 63, 144. "The author" and "the user" both appear. State once that they are the same single user.
* **N12. [FeatureRange]** Lines 15-16 vs 74-78. The Overview says "the same eight tools"; the Goals say at most eight, and five when nothing is writable. Say "at most eight".
* **N13. [DetailedRange]** Lines 1018-1019. Status becomes "Approved" only after verification passes, but a reader expects design approval before the build. Use "Implemented", or describe the approval step before building.
* **N14. [DetailedRange]** Lines 961-963 vs 375. Item 17 says every write returns "ref, URL and new version" and evicts "the ref", but `add_comment` returns a comment id, and for `create_page` it is unclear which ref is evicted. Give return values and cache eviction per tool.
* **N15. [DetailedRange]** Lines 819-820, 1082 vs 247-248. `KB_AGGREGATOR_HOME` appears only in the detailed plan. State whether the default config path and audit path follow it.
* **N16. [FeatureRange]** Lines 24-25. The repo's starting state can only be inferred from the file list. State that there is no code yet, and whether `docs/ARCHITECTURE.md` has been or will be deleted.

---

**Not checked by this reviewer:** vendor facts (endpoint names, package versions, the Notion 600-per-minute figure, the data source API version). The reviewer flagged one unverified risk: Atlassian scoped API tokens may have to call the `api.atlassian.com/ex/confluence/<cloudId>` gateway rather than the site `base_url` shown at line 284, which would affect the config and the Confluence adapter.
