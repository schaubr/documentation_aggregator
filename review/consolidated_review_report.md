# Consolidated Review Report: Documentation Aggregator design

**Target:** `docs/designs/documentation-aggregator.md` (1,126 lines; FeatureRange 1-761, DetailedRange 762-1126)
**Mode:** consolidated (Stages 5 → 6 → 7 → 8 → 9, no checkpoints), run on 2026-11-28
**Context:** 17 local copies of the design's cited sources (`review/context/`)
**Stage reports:** `zoom_out_report.md`, `comprehension_report.md`, `critic_report.md`, `intermediate_zoom_out_report.md`, `implementation_readiness_report.md`

## Reviewer Status

| Stage | Reviewer | Status | Blocker | Major | Nit |
| --- | --- | --- | --- | --- | --- |
| 5 Initial Zoom Out | `egm-zoom-out` | completed | 1 | 7 | 7 |
| 5 Initial Zoom Out | `egm-inventive-catalyst` | completed | 0 | 4 | 2 |
| 6 Comprehension | `egm-comprehension` | completed | 0 | 7 | 16 |
| 7 Critic | `egm-design` | completed | 1 | 9 | 9 |
| 7 Critic | `egm-structural` | completed | 0 | 6 | 7 |
| 7 Critic | `egm-style` | completed | 0 | 9 | 7 |
| 8 Intermediate Zoom Out | `egm-zoom-out` | completed | 0 | 2 | 2 |
| 9 Implementation Readiness | `egm-implementation-readiness` | completed | 4 | 19 | 17 |
| 9 Implementation Readiness | `egm-codebase-details` | completed | 1 | 18 | 22 |
| 9 Implementation Readiness | `egm-style` | completed | 0 | 13 | 18 |
| | **Total raw** | | **7** | **94** | **107** |

No reviewer failed. All were dispatched directly from the main context, because the synthesizer has no subagent tool in this harness.

---

## Bottom line

**Not ready to approve, and not ready to build.** The problem statement holds up, and the core idea of one process, a required `profile` and federated search survived every lens. The design has three kinds of trouble:

1. **A decision sequenced after the work it decides.** Phase 0, which settles whether Notion search needs an index, runs after almost everything is built, and the doc itself expects it to fail.
2. **A safety claim that rests on a client setting the server cannot see.** The only barrier to a wrong-customer write is the approval prompt, and one "always allow" removes it for every customer at once.
3. **Machinery the release does not need, which creates most of the bugs.** Of the 6 consolidated Blockers, 4 sit in features that no user journey uses (`replace`, `query`, the probe cache, the request queues). Deleting them is cheaper than fixing them.

All load-bearing vendor claims behind the Blockers were spot-checked against the saved sources and hold: the SDK's own 429 retry, pre-signed expiring file URLs, the `markdown_version` v1 deprecation, MCP having no sessions, and workspace-owned Notion connections with a selected tool list.

## Decisions for the author (do these first)

These five calls clear most of the list. The first two are Blockers whatever else you decide. Stage 8's audit shows that adopting all five makes the document **shorter** (about 25 lines added, 150 or more deleted).

| # | Decision | Recommendation | Clears |
| --- | --- | --- | --- |
| **DEC-1** | How Notion content search is solved | **Run Phase 0 first** (build step 1, a throwaway script). Measure title search + CQL against a **probe-filtered Alternative B** (hosted `notion-search` on a workspace-owned connection limited to that one tool, every hit confirmed by the existing `probe()`). Adopt B if title search misses. SQLite FTS only if both miss. **Drop Postgres.** | A1, A13 and the whole index thread (11 places in the doc) |
| **DEC-2** | Cross-profile writes | Close the open question with a stated decision. **Practical:** write in the Threats table, Risks and README that write tools must stay on "ask every time", because "always allow" removes the only check, for all customers. **Ideal:** a server-side confirmation the model can't satisfy (MCP elicitation on each write; client support unverified). Do not build the `crossProfile`/`ack` arguments: the injected model can fill them in. | A2 |
| **DEC-3** | `update_page` modes | **Append-only in release 1.** No journey uses `replace`. Append can't overwrite, so the hash, `expectedVersion`, `hasMacros` and the race window all go. Trade-off: the model can't fix text in place, so it proposes fixes as a comment or an appended note. | A3, A8 |
| **DEC-4** | `browse` and `query` | **Cut from release 1.** No journey uses them. Notion's Markdown already lists child pages, so `fetch` covers navigation. | A5, A9 |
| **DEC-5** | Caches and rate limiting | **Drop the fetch cache, the probe cache and the request queues.** The Notion SDK owns its retries. Confluence gets one 429 retry if `Retry-After` fits the time left, and otherwise an error. One interactive user is far from 600 requests per minute. | A4, A6, A10 |

DEC-1 and DEC-3 reverse earlier author decisions (line 200: "hosted MCP server not used"; CUJ 3 as written), so they need explicit sign-off.

---

## Prioritized action items

"Moot if" names the decision that removes the item. Otherwise apply the fix given.

### 🔴 Blockers

**A1. The Notion search question is decided after the build, and the design expects it to fail.**
Phase 0 is build step 4, after the core, both adapters (read *and* write), the server and the CLI. The doc calls an index "likely, not hypothetical" (124-125). The fallback it specifies, Postgres with per-profile schemas, roles, pools and a sync job, is the heaviest option and adds no isolation the registry doesn't already give. The tool-count argument against Alternatives A and B is overstated: workspace-owned Notion connections expose only admin-selected tools (context 13, 186-198), and the author qualifies for MCP tokens (context 12, 414-424).
*Fix:* DEC-1. Restate Problem 1 and the A/B cons with selected-tool counts, and record the Phase 0 outcome in the decision table before anything else is built.

**A2. The only control against a wrong-customer write is a client prompt the user can switch off, and the proposed guard can't be built.**
Customer mixing is called "a confidentiality breach" (53-54), yet writes ship in release 1 with the approval prompt as the only preventive control (63-70, 602-605, 687). Annotations are hints (context 11, 71). One "always allow" on the single shared `update_page` removes the check for every customer. The open-question guard keys on "the same session", but MCP has no sessions (context 10, 527-531), and Claude Desktop shares one process across conversations (232). The audit log, version check and macro refusal are listed as protections, but they only detect a write or limit its damage.
*Fix:* DEC-2. Rewrite 60-61, 602-605 and 687 so they say what the prompt does and doesn't guarantee, and add the README rule.

**A3. The Notion version hash changes on every read of a page with files or images.**
The hash covers Markdown that contains pre-signed, expiring file URLs (context 04, 121 and 246). Every `update_page`, append included, on such a page is refused permanently.
*Fix:* moot if DEC-3. Otherwise strip URL query strings before hashing and test with an image page.

**A4. Two retry layers make the stated retry rule, the 5-second timeout and test 28 impossible together.**
The Notion SDK already retries 429/529 for up to 60 s, more than once (context 02, 65). The 10-second cap guarantees a second 429 when `Retry-After` is longer. Confluence spacing claims a "documented limit" that Atlassian doesn't publish.
*Fix:* DEC-5. One retry owner per adapter. Fail at once when `Retry-After` exceeds the time left. Call Confluence spacing an estimate, or delete it.

**A5. `query` can escape the configured Confluence spaces.**
`AND space IN (...)` is appended without parentheses, so an `OR` in model-written CQL escapes it, and `ORDER BY` breaks it. The claim at 448-449 is false as specified.
*Fix:* moot if DEC-4. Otherwise build `(<cql>) AND space IN ("…")`, reject `ORDER BY`, and test with `OR`.

**A6. The Notion probe cache can resolve one customer's link with another customer's token.**
"Caches the winner" has no key. Keyed on page id alone, a URL first resolved under `customer-a` and then passed under `customer-b` reads A's page, breaking CUJ 4.
*Fix:* DEC-5 (drop the probe cache). Otherwise key it on `(profile, pageId)` and add the cross-profile test.

### 🟡 Major

**A7. Set `markdown_version: "v2"` on every Notion Markdown call.** v1 is deprecated, and the next Notion-Version rejects it (context 04, 36-40). Pinning `Notion-Version` doesn't help (row 704 is wrong). Do it before golden tests exist, because switching later changes every hash.

**A8. `replace` destroys content the guards don't see.** Confluence: images, links, task lists and inline-comment anchors pass the two-tag check and are deleted. Notion: `<unknown>` blocks, comments on replaced blocks, and a `replace` built from one partial chunk. *Fix:* DEC-3. If `replace` stays: an `/<(ac|ri):/` check, refuse Notion pages with `<unknown` or `truncated`, allow `replace` only after the final chunk at that version was served, never set `allow_deleting_content`, and align goal 101-103 with the rule.

**A9. `browse` and `query` are underspecified.** Roots are wrong (database rows and nested pages), `QueryRequest` is empty, there's no cursor input, database ids are confused with data source ids, space keys with space ids, and the 200-page cap is silent. *Fix:* DEC-4. If kept, apply `implementation_readiness_report.md` R-M6 to R-M8.

**A10. The fetch cache causes CUJ 3's refusal loop and a stale-overwrite path.** A refusal isn't a write, so the cache isn't cleared, and the model re-fetches version 7 for up to 5 minutes. Or it reuses the version number from the refusal with stale content, and the check passes. *Fix:* DEC-5 (drop the cache). The refusal says "fetch again" without echoing the new version while `expectedVersion` exists.

**A11. Read tools are an unprompted, unaudited channel into another customer's tenant.** Injected text can make the model run `search(profile: customer-b, query: "<A's text>")`, and read-only tools usually run without a prompt (context 11, 39). *Practical fix:* name this in threat row 688 as an accepted risk, and state that reads aren't audited. *Ideal:* content-free audit lines for all calls.

**A12. `fetch` sends the page twice, and one copy has no untrusted-content markers.** The structured `Doc.markdown` repeats the wrapped text without markers, and snippets are unwrapped. The fixed marker strings can be forged by page content. *Fix:* no output schema on `fetch` (one text block), a random token in both markers, and wrap or drop snippets.

**A13. Phase 0 is undefined in the spec, and its gate can't fail.** It is defined only at 1104. Rules conflict (16/20 "to be confirmed" vs a fixed trigger). URLs are compared as strings, per-source recall is undefined, "reaches 16/20 or triggers item 31" always passes, and only mean latency is printed. *Fix:* one Phase 0 paragraph by the search goal: who writes the questions, what `query` holds, one rule, id-based matching, max latency checked against 6 s.

**A14. The build phases don't compile on their own.** Phase 3 registers write tools built in phase 5, and adapters need `formatRef` from a later phase. *Fix:* reorder (item 13 and test 24 into phase 1), read-only `server.ts` in phase 3, and a five-tool smoke test.

**A15. The chunking contract is contradictory and can loop.** The cache is keyed by ref while adapters chunk, `truncated` has two meanings, and a line longer than `maxChars` gives `nextOffset === offset`. *Fix:* adapters return full Markdown, the tool layer chunks, split `sourceTruncated` from `nextOffset`, cut hard when there's no newline, and refuse `offset >= length`.

**A16. Confluence addressing will likely fail on first call.** `base_url` ends in `/wiki` and every path starts with `/wiki`. Scoped API tokens may require the `api.atlassian.com/ex/confluence/<cloudId>` gateway (unverified). *Fix:* `base_url` is the site origin. Verify the gateway in Phase 0 with `check`, and split `site_url`/`cloud_id` if needed.

**A17. Search returns Confluence blog posts that nothing else can open.** *Fix:* `type = page` in the CQL, or a full `blogpost` kind.

**A18. Write contracts, error mapping and audit outcomes are left to the implementer.** Return shapes contradict the Tools table, and Notion's new version needs an unmentioned extra call. Backend errors have no `UserError` mapping, so a CQL typo reaches the model as "Internal error". Audit outcomes and codes are undefined, and adapter errors aren't audited. A Notion write can be saved and still return 503 (context 02, 213-239), which invites a duplicate. *Fix:* see R-M9 and R-M10. A write 503 becomes "may have been saved; fetch before retrying".

**A19. The content-conversion rules are unspecified and lossy.** Per-macro Markdown output isn't given, so the golden files become the spec. CDATA code bodies are dropped by turndown, raw HTML in model Markdown passes into Confluence storage, and `<input>` isn't self-closed. *Fix:* see R-M11 and R-M12.

**A20. The 5-second search timeout isn't enforced.** The signal may never reach the SDK, `allSettled` waits for adapters that ignore it, and fake timers likely don't drive `AbortSignal.timeout`. *Fix:* federation races each call against its own timer, use an injectable `timeoutMs`, and set timeouts on all other backend calls.

**A21. Profile-boundary rules and tests are incomplete.** Out-of-profile `sources` ids aren't refused (403-404) or tested. Two sources may share a Confluence host or Notion workspace. `spaces` reads like an access boundary but only filters search. *Fix:* refuse foreign source ids, reject duplicate `base_url`s, state that `spaces` is a search filter, and add the three missing cross-profile tests or narrow line 82.

**A22. The text the model reads is not written.** The `instructions` string and tool and parameter descriptions are only outlined, though the design relies on the model choosing the right profile. *Fix:* write them out in item 18.

**A23. Test, coverage and lockfile gaps.** There's no `vitest.config.ts` threshold, `secrets`, `limits` and `policy` have no tests, `typecheck` skips tests, the fixture glob isn't allowed, and there's no `package-lock.json` for `npm ci`. *Fix:* see R-M17 and R-M23.

**A24. Secrets and redaction are weaker than claimed.** Redaction covers logs and errors, not results. Test 30 can't fail. base64(`user:token`) isn't redacted. `env:` tokens can sit in plain text in the client config. The Keychain doesn't protect against processes running as the user. *Fix:* redact every result, register the base64 form, trim and validate secrets, keep `env:` for tests only, add one sentence on the Keychain's limits, and make test 30 meaningful.

**A25. Correct the overclaims and citations.** Overview "the same eight tools" (actually at most eight). "One failing source never fails the call" (false for one-source profiles). "So this check is atomic" (Confluence does it, so cite the v2 update reference). The Confluence "documented rate limit" doesn't exist. Row 704's "Atlassian staff ... until a v2 equivalent exists" isn't in the source (context 09, 9). The line 731 link is a 404 (cite the historical changelog of 28 June 2021). "SDK version pinned" is wrong (caret ranges). "18 or more tools" is uncited. "Verified by automated tests" is claimed while Status is Proposed. "Notion no longer monitors" is broader than its source.

**A26. Fix the structure, mostly by deleting.** Promote "Additional Resources" and "Future Improvements" to H2, and make "Changes from the original plan" and "Sources" real headings. Promote Risks and add "macOS only" to Non-Goals. Drop the seven "Rejected by author:" prefixes (the standard bars unlinked attribution) and restate Alternative F as a trade-off. Keep **one** decision table, not two plus the Overview. Delete the wrong write diagram. Keep endpoints and SDK calls once, in the Implementation Plan (the Technical Plan and plan copies already drift). State each NFR once. Take the guard and the index out of Future Improvements.

### 🟢 Nits

**A27. Define terms once in the Overview:** profile, source, ref; `kb` / `kb-aggregator` / "Documentation Aggregator"; MCP, CQL, EGM; author = only user; the repo has no code yet; whether `docs/ARCHITECTURE.md` is deleted.

**A28. Profile names:** `z.enum` already puts every customer name into every conversation, so require `profile` on `list_sources` too, drop the profile `label` (or add it to the schema), and tell users to choose neutral profile names if the customer list is confidential.

**A29. Simplify merging:** with one constant, RRF equals round-robin by rank, and Notion and Confluence URLs never collide. Write "interleave by rank", break ties by config order, and fix the `federatedSearch` parameter order.

**A30. Wording:** informal or subjective phrases (48 "weak", 86 "honest", 563 "Working in a day", 705 "barely affected", and others); logic slips (83-85 results can't appear in a prompt, 94-95 the timeout case is unbounded, 597-599 the option A pro only); line-broken code spans; optional heading renames; inline links for the 600/min figure and hosted-token reach; delete the unused sources at 742 and 749.

**A31. Plan precision:** the config schema details, Notion and Confluence adapter details (title property, `properties.title`, quoted space keys, host list, `?v=`/`?p=` URLs, queue arithmetic), shared `buildRegistry`, the unused `bin`, the `check` exit code, the stdout rule scoped to `serve`, notation consistency (`<id>`, `httpFetch`, `src/index/`). See R-N1 to R-N8 and R-M24.

**A32. Small doc items:** "Implemented" rather than "Approved" after the build; state whether config and audit paths follow `KB_AGGREGATOR_HOME`; per-tool return values in item 17.

---

## If you only do five things

1. Take **DEC-1**: run Phase 0 as a script this week, with Alternative B in the same run.
2. Take **DEC-2**: write down the cross-customer write decision and the "never always-allow" rule.
3. Take **DEC-3, DEC-4 and DEC-5**: cut `replace`, `browse`, `query`, the caches and the queues. That clears four Blockers by deletion.
4. Apply **A7** (`markdown_version: "v2"`) and **A16** (Confluence addressing). Both break on day one otherwise.
5. Apply **A26**'s deletions, then re-run Stage 9 on the slimmer plan.

---

## Traceability Matrix

Raw IDs: **Z-** Stage 5 zoom-out · **IC-** Stage 5 inventive catalyst (IC-O1/O2 = its two observations outside its lens) · **C-** Stage 6 · **D-/T-/S-** Stage 7 design, structural, style · **N-** Stage 8 · **R-** Stage 9 deduplicated items (each R- item lists its raw `IR-`/`CD-`/`S9-` IDs in `implementation_readiness_report.md`).

| Action | Raw findings |
| --- | --- |
| A1 (DEC-1) | Z-B1, Z-M1, Z-M2, IC-F4, IC-F6, C-M6, D-M7, D-M8, S-N2 (tool-count part), S-N3, R-M19, Stage 8 rec. 2c |
| A2 (DEC-2) | D-B1, Z-M7, IC-F1, C-M2, C-M7, S-M4, S-M5, T-N7 (guard part), Stage 8 rec. 2a |
| A3 | R-B1, Z-M4, D-M2 |
| A4 (DEC-5) | R-B2, Z-M5, IC-F5, D-M6 (retry part), S-M8, C-N4, Stage 8 rec. 2d |
| A5 | R-B3, D-M4 (first half), C-M4 |
| A6 | R-B4, C-N7 |
| A7 | Z-M3, IC-O1, D-M1, R-M3 |
| A8 (DEC-3) | N-M1, IC-F2, D-M5, D-N7, S-M3, S-M6, Z-N7, R-M20, Stage 8 rec. 2e |
| A9 (DEC-4) | Z-M6, IC-O2, C-M5, C-N10, D-N5, R-M6, R-M7, R-M8, Stage 8 rec. 2g |
| A10 (DEC-5) | IC-F3, D-M3, Z-N1, Stage 8 rec. 2b |
| A11 | D-M9, Stage 8 rec. 2h |
| A12 | N-M2, D-N1, R-M21 |
| A13 | C-M1, T-M5, R-M15 |
| A14 | R-M1 |
| A15 | R-M2, D-N4 |
| A16 | R-M4, R-M22 |
| A17 | R-M5, C-N6, D-N6 |
| A18 | R-M9, R-M10, D-M6 (write-503 part) |
| A19 | R-M11, R-M12 |
| A20 | R-M13 |
| A21 | R-M14, C-M3, D-M4 (second half), D-N9, Z-N4, Stage 8 rec. 2f |
| A22 | R-M16 |
| A23 | R-M17, R-M23 |
| A24 | R-M18, D-N3, Z-N5 |
| A25 | S-M1, S-M2, S-M7, S-M9, S-N2 (other parts), Z-N6, D-N2, T-M6, C-N12 |
| A26 | T-M1, T-M2, T-M3, T-M4, T-N5, T-N6, T-N7 (index part), D-N8, S-N5, S-N7, Z-N2, Z-N3, C-N2, C-N5, C-N9 |
| A27 | C-N1, C-N8, C-N11, C-N16, S-N4 |
| A28 | N-N2, C-N3 |
| A29 | N-N1, R-N4 |
| A30 | S-N1, S-N6, T-N1, T-N2, T-N3, T-N4 |
| A31 | R-N1, R-N2, R-N3, R-N5, R-N6, R-N7, R-N8, R-M24 |
| A32 | C-N13, C-N14, C-N15 |

**Coverage check:** every raw ID from Stages 5-8 and every R- item from Stage 9 appears at least once above.

## Disagreements between reviewers (resolved here)

* **Cross-profile writes (A2):** `egm-design` wants a user-satisfied control (elicitation or `--write-profile`). `egm-inventive-catalyst` wants an acknowledgement argument with a time window. Stage 8 wants a documented decision. This report takes Stage 8's practical position with elicitation as the upgrade path. The acknowledgement argument is rejected because the injected model can supply it, and `--write-profile` reverses the author's core requirement.
* **Fetch cache (A10):** fix it (`egm-inventive-catalyst`) or drop it (`egm-zoom-out`, Stage 8, and `egm-design`'s "simplest option"). Drop wins: one user, 1-2 requests per fetch.
* **Index fallback (A1):** SQLite (Stage 5) vs probe-filtered B (Stage 5 inventive, Stage 7 design, Stage 8). B first, SQLite only if B misses, Postgres not at all.
* **Severity of attribution (T-M4):** `egm-structural` notes that a literal reading of the standard's "must not" makes it a Blocker. Kept at Major, because each rejection still carries a technical reason.

## Not verified by any reviewer

Elicitation support in Claude Desktop and Claude Code; which part of a tool result (`structuredContent` or text) each client passes to the model; the scoped-token gateway; CQL operator precedence; `@notionhq/client` option names (retry, timeout, signal); whether signed URLs change on every read (strongly implied by context 04); vitest fake timers and `AbortSignal.timeout`; npm versions; Confluence v2 endpoints beyond search; the AI-credit cost of hosted Notion search. Most of these can be settled in the Phase 0 script.
