# Goldfish Review Report: Stage 8, Intermediate Zoom Out

**Target:** `docs/designs/documentation-aggregator.md` (lines 1-1126)
**Inputs audited:** `zoom_out_report.md` (Stage 5), `comprehension_report.md` (Stage 6), `critic_report.md` (Stage 7)
**Context:** `review/context/` (the reviewer used 02, 04, 12, 13, 16)
**Scope note:** the run has no checkpoints, so the document was not edited after Stage 5. This stage therefore audits the fixes Stages 6 and 7 propose, instead of re-reviewing unchanged text.

## Reviewer Status

| Reviewer | Status | Blocker | Major | Nit |
| --- | --- | --- | --- | --- |
| `egm-zoom-out` | completed | 0 | 2 (new) | 2 (new) |

## Verdict

If every Stage 6 and 7 proposal were applied as written, the document would grow by about 100 lines: a reach table, a per-client approval paragraph, an index paragraph, a session definition, a Limits list, a Likelihood column, a per-call log with hashes, and an acknowledgement mechanism. Only about a third of the items are needed, and each fits in one or two sentences. Most of the rest become unnecessary once **six root decisions** are made:

1. Run Phase 0 before the build.
2. Drop `browse` and `query` from release 1.
3. Drop the fetch cache and the request queues.
4. Make `update_page` append-only (new in this stage, N-M1).
5. Record a closed, documented decision on cross-profile writes.
6. Use the probe-filtered Alternative B as the Notion search fallback, not Postgres.

Applied that way, the document gets **shorter**: about 20-30 lines added and 150 or more deleted.

IDs: C- = Stage 6; D-, T-, S- = Stage 7 design, structural and style; Z-, IC- = Stage 5 zoom-out and inventive catalyst; N-M, N-N = new findings below.

---

## 1. KEEP / SHRINK / CUT

| Items | Proposal | Verdict | Smallest form or reason |
| --- | --- | --- | --- |
| C-M1, T-M5, S-N3 | Phase 0 paragraph; define "first release" | SHRINK | One paragraph under the search goal (90-93): Phase 0 runs before the build (Z-B1); the author writes 20 questions per profile; `query` holds the keywords the model would send; one fixed rule of 16 of 20 in total (drop "to be confirmed" at 92-93 and per-source recall at 992); the outcome goes in the decision table. The "do writes wait" and "first release" questions disappear once Phase 0 comes first. |
| C-M2, S-M4, D-B1 (minimum) | Per-client paragraph on what approval guarantees | SHRINK | S-M4's rewrites at 60-61 and 687 plus one README rule (item 22). No per-client paragraph: it describes vendor UI the design does not control, and it will go stale. |
| C-M3, D-M4 (second half) | Per-backend reach table; enforce `spaces` through `spaceId` | CUT | One clause at 287: `spaces` filters search and is not an access boundary. D-N9's duplicate-`base_url` rule makes that safe. |
| C-M4, C-M5, D-M4 (first half), D-N5, C-N10, D-N6 (folders) | CQL parentheses, database vs data source, `QueryRequest`, roots | CUT | Not needed once `browse` and `query` leave release 1 (Z-M6). If `query` stays, keep only `(<cql>) AND space IN (...)` with one `OR` test, and one sentence on the data-source mapping. |
| C-M6, D-M7 | Index attribution, prerequisites, file list; re-crawl, deletions, `>=`, data at rest | CUT | Don't specify an index that may never be built. The Phase 0 paragraph and decision 2c replace it. Keep these lists as a checklist for a later index design. |
| C-M7 | Define "session" | CUT | Nothing depends on a session once the open question is closed (2a). |
| C-N1, C-N8, C-N11, C-N16, S-N4 | Define profile, source and ref; link the three names; expand MCP and CQL; author = user; no code yet | KEEP | Two or three sentences in the Overview. |
| C-N2, C-N9, T-M4, D-N8, S-N5 | Config-warning reference, who-decided labels, seven "Rejected by author:" prefixes | SHRINK | Delete the clause at 202 and the seven prefixes. One "Decided by" column in the single decision table (section 3). Net deletion. |
| C-N3 | Profile label | SHRINK | Remove "with its label" (368) and `label` (926). Moot under N-N2. |
| C-N4, D-M6 (retry, pause, timeouts), S-M8, S-M6 (queue-gap wording) | Queue arithmetic, one retry layer, pause, spacing claims | SHRINK | Per 2d, delete the queues and spacing claims, so nothing is left to reconcile. |
| C-N5 | Route refusals through the audit log in the write diagram | CUT | Delete the diagram (453-473). The bullets say the same, and item 17 is already right. |
| C-N6, D-N6 | Blog posts, `fetch` per kind, folders, short links | SHRINK | Use `type = page` in the CQL (409). `Kind` shrinks to page only once `browse`/`query` go. Other URL forms keep the existing refusal. |
| C-N7 | Notion host list; key the probe cache on profile | SHRINK | Delete the probe cache (336-337, 919). One `GET` per Notion source costs nothing for one user, and removes the risk of a cached entry crossing profiles. Name the Notion hosts in a short phrase. |
| C-N12, S-M1, C-N13, C-N15 | "At most eight"; "Implemented" not "Approved"; scope of `KB_AGGREGATOR_HOME` | KEEP | Word or clause edits at 15-16, 1018 and 819-820. |
| C-N14 | Return values and cache eviction per tool | CUT | Return values are already in the Tools table (373-375), and eviction goes with the cache. Correct item 17 (961-963). |
| D-M1 | `markdown_version: "v2"` | KEEP | One bullet, a corrected row 704, golden tests against v2. |
| D-M2 | Strip query strings from signed URLs before hashing | CUT under N-M1 | KEEP (one regex and one test) only if `replace` stays. |
| D-M3, IC-F3 | Cache invalidation; leave the version out of the refusal; per-process ref/version set | CUT / SHRINK | Drop the cache (2b). Keep the refusal text "the page changed, fetch it again" only while `expectedVersion` exists. CUT the ref/version set. |
| D-M5, S-M3 | One `ac:`/`ri:` regex; refuse Notion `<unknown`/truncated; name the recovery path | CUT under N-M1 | If `replace` stays, KEEP the regex and the truncated/unknown refusal, align goal 101-103, and delete the tag list. |
| D-M6 (write 503) | "May have been saved; don't retry" | KEEP, smallest form | One error mapping in the Notion adapter. Skip `committed_resource_id` handling. |
| D-M8, S-N2 ("18 or more tools") | Correct tool counts; add probe-filtered B | KEEP | Reword Problem 1 and the A/B cons. B replaces the Postgres section (2c), so the net change is a reduction. |
| D-M9 | Read-channel threat row; per-call log with hashes; guard on free-text reads | SHRINK | Rewrite row 688 to name the read channel as an accepted risk, and state that reads are not audited. CUT the hashes (a hash shows a query happened, not that A's text was in it). CUT the read guard (it would interrupt every search). |
| D-N1 | Random markers; escape marker-like lines | SHRINK | A random token per response in both markers. No escaping. |
| D-N2, S-M7, S-M9, T-M6 | Citations, "pinned", "atomic" | KEEP | Rewording only. Fix or delete the 731 link (it goes with the hash under N-M1). |
| D-N3 | Keychain `-T ""`, local-compromise threat row, `env:` test flag, base64 redaction | SHRINK | One sentence: the Keychain does not protect against processes running as the user (out of scope), and `env:` is for tests. KEEP base64(`user:token`) redaction (one line). CUT `-T ""`, which means a Keychain prompt per token at every start in both clients, and CUT the flag. |
| D-N4 | Split `truncated` | SHRINK | Drop its chunking meaning; `nextOffset` already says more follows. |
| D-N7, S-M6 | Race-window wording; Likelihood column | CUT under N-M1 | Otherwise a one-word reword and no new column. |
| D-N9 | Reject duplicate `base_url`s; compare workspace ids in `check` | SHRINK | Keep the validation rule and test. `check` prints which workspace or site each token belongs to, so the user can spot a mix-up without comparison code. |
| T-M1, T-M2, T-N2 | Heading levels; broken code spans | KEEP | No size change. |
| T-M3 | `## Risks and Limits`, Limits list, ceilings | SHRINK | Promote the Risks heading and add "macOS only" to Non-Goals (110). CUT the Limits list (it repeats rows 699, 700, 702) and the ceilings (one user, three sources, no cache). |
| T-N4 | More inline links | SHRINK | Only for the 600-per-minute figure and the hosted-token reach. Delete the unused sources at 742 and 749. |
| T-N5, T-N6, T-N7, S-N5 | Duplicated tables, requirements, bullets | KEEP, as deletions | See section 3. |
| S-M2, S-M5, S-N6 | Logic rewrites | KEEP | Same length as the current text. |
| T-N1, T-N3, S-N1 | Rules, heading names, informal wording | CUT | Cosmetic. Fix only line 48 ("weak" becomes "matches titles only"). |

---

## 2. Competing fixes: one recommendation each

### a. Cross-profile write control: document the risk and close the question
* **Do:** apply S-M4 at 60-61 and 687. In row 700 and the README, state that "always allow" on any write tool removes the only check, for every customer at once. Replace the open question (133-136) with the decision "no server-side guard in release 1".
* **Why not the others:**
  * `crossProfile: true` and `cross_profile_ack` are arguments the injected model can fill in itself. They add last-read state, a time window and an overlap scan without stopping the write.
  * `--write-profile` reverses the author's decision to write to several customers in one conversation (14-15), and still lets A's text land in whichever profile is writable.
  * Elicitation is the only option the model cannot satisfy, but it adds a second prompt to every write, and support in both clients is unverified.
* **Upgrade path:** if the author will not keep write tools on "ask", go next to elicitation on writes (after checking both clients), not to the acknowledgement arguments or the flag.
* **Makes unnecessary:** C-M2's per-client paragraph, C-M7, IC-F1 steps 1-4, D-B1 options (a) and (b), and the Future Improvements bullet at 753-754. **D-B1's Blocker is answered by a decision written into the document, not by code.**

### b. Fetch cache: drop it
`fetch` costs 1-2 requests, there is one user, and the cache causes both the CUJ 3 refusal loop (IC-F3) and the stale-overwrite path (D-M3). Chunks from separate calls may come from different versions, but each chunk header shows its version. **Makes unnecessary:** IC-F3's offset rule and `finally` eviction, D-M3's clearing rules, C-N14, `TtlCache`, the cache mitigation in row 703, and the cache half of the Limits component.

### c. Notion search fallback: run Phase 0 first, measuring two options together
* **Measure:** (1) title search plus CQL as designed; (2) Alternative B probe-filtered: hosted `notion-search` through a workspace-owned connection limited to that tool (context 13, 186-198), with every hit confirmed by the existing `probe()`.
* **Rule:** adopt B if title search misses 16 of 20. Consider SQLite full-text search only if B also misses. Drop Postgres.
* **Why:** B reuses Notion's content search, `probe()` and the MCP SDK client already in the dependencies. It needs no sync job and keeps no local copy of customer content, so D-M7's problems never arise (search as inventory, withdrawn pages staying searchable, boundary-minute misses, content at rest on the laptop). Per-profile Postgres roles add no separation the registry does not already give (IC-F6).
* **Caveats:** B reverses the decision at line 200, so the author must sign off. It costs a second token per workspace and possibly AI credits (unverified); Phase 0 measures both.
* **Makes unnecessary:** 538-553, item 31, C-M6, D-M7, Z-M2, IC-F6, the Non-Goal at 122-125, and the `pg` dependency.

### d. Rate limits: take Z-M5
Notion relies on the SDK's retry. Confluence gets one 429 retry when `Retry-After` fits in the remaining time, and otherwise an error. No queues, no spacing. The SDK already retries with `Retry-After` and backoff (context 02, 65), and one interactive user doesn't approach 600 requests per minute. **Makes unnecessary:** IC-F5, the retry parts of D-M6, C-N4, S-M8, item 8.

### e. Data loss from `replace`: ship `update_page` as append-only
See N-M1. IC-F2's `edit` mode is not the smaller fix: on Confluence it sends the whole body through turndown and marked, which is exactly the loss it is meant to avoid.

### f. `spaces`: call it a search filter and reject duplicate `base_url`s
Not the reach table (C-M3), and not a `spaceId` check on every call (D-M4).

### g. `browse` and `query`: cut them from release 1 (Z-M6)
Notion Markdown already lists child pages as `<page url=...>` (context 04, 113), so `fetch` covers navigation. Fixing CQL parentheses and the data-source mapping is work on tools no user journey uses.

### h. Read channel into another customer's backend (D-M9): name it as accepted in row 688
No per-call log with hashes.

---

## 3. Deletions to offset the additions

The KEEP and SHRINK items add about 20-30 lines. These deletions remove 150 or more:

* **27-31:** the "In short" sentence (repeats the decision table).
* **194-203 and 711-723:** two tables recording the same six decisions. Keep one, at 194, with columns Topic | Decision | Original plan | Decided by. This also settles T-M2.
* **453-473:** the write sequence diagram (repeats 475-505 and is wrong, C-N5).
* **Endpoint-level text the Implementation Plan repeats:** 406-411 vs 877-878 and 894-897; 426-449 vs 878-886 and 898-903; 478-502 vs 885-886 and 903-908; 245-264 vs 979-983; 403-419 vs 937-942. Keep endpoints and SDK method names once, in the items, and keep the rules in the Technical Plan. This is the largest offset. Z-N3 raised it and no later stage acted on it; C-N5 and Z-N2 are already cases of the two copies drifting apart.
* **669-671** (repeats 94-95) and the first sentence of **664-665** (repeats 104-105).
* **753-755:** Future Improvements bullets that repeat the open question and the Non-Goal.
* **The index in eleven places:** 122-125, 203, 420-422, 517-518, 538-553, 674-675 (index clause), 720, 755, 781 (`pg` clause), 1085-1095, 1106. Replace all with the Phase 0 paragraph.
* **625-635:** Alternative E is a variant of D with the same con. Fold it into one sentence of D.
* **637-647 (optional):** Alternative F; the decision table already records it.
* **742, 749:** sources the body never uses.
* **If 2b, 2d, 2g and N-M1 are adopted:** cache (214, 241, 441-442, 846, 951, 961); queues (526-531, 875-876, 894, item 8); `browse`/`query` (extra kinds at 305, 352-353, 371-372, 443-449, 880-884, 899-903, `Page<T>`); the Notion content hash (318 comment, 490-499, 702, 722, 731, 1059-1061); the probe cache (336-337, 919).

---

## 4. New findings (missed by Stages 5, 6 and 7)

### N-M1. `update_page` should be append-only in release 1. Severity: Major
* **Affected Scope:** 98-103, 163-169, 318, 374, 465-466, 484-499, 601-605, 701-702, 722, 856-857, 885-886, 904-907, 1059-1061, 1070-1072
* **Rationale:** Across three stages, reviewers found five ways `replace` loses data or blocks work, each with its own patch: `ac:`/`ri:` elements, Notion `<unknown>` blocks, a replace built from one partial chunk, the Notion race window, and false conflicts from signed URLs. No user journey uses `replace`. Append needs none of those patches. Notion `insert_content` with `position: end` (context 04, 495-510) cannot overwrite anything. Confluence append is a server-side read-modify-write, and the version+1 `PUT` already refuses if someone saved in between (487-489). So `expectedVersion`, the Notion content hash, the double re-read, the `hasMacros` guard and their tests all go. CUJ 3 shrinks to a Confluence-only line: "409, refused, nothing written".
* **Trade-off:** release 1 cannot fix text in place; the model proposes a fix as a comment or an appended note. Add `replace` (or Notion `update_content`) when a journey needs it. If the author keeps `replace`, D-M5 and D-M2 become KEEP.

### N-M2. `fetch` returns the page content twice, and the structured copy has no untrusted-content markers. Severity: Major (conditional)
* **Affected Scope:** 238, 316-320, 366-375, 438-440, 687, 947-952
* **Rationale:** Item 16 registers output schemas, and `fetch` returns the `wrapUntrusted` text plus the structured `Doc`, whose `markdown` field holds the same content without markers. So up to 20,000 characters come back twice per call, which works against Problem 1's argument about context cost. If a client passes `structuredContent` to the model, the first control in the threats table (687) is bypassed. The reviewer did not verify which part each client passes on.
* **Fix:** no output schema on `fetch`; return one text block with the header and markers. The fix is a deletion.

### N-N1. Reciprocal rank fusion reduces to interleaving by rank. Severity: Nit
* **Affected Scope:** 399, 415-419, 937-942, 1042-1043
* **Rationale:** With the same constant for every list, RRF orders hits exactly as a round-robin by rank. Cross-source duplicates cannot occur, because Notion and Confluence URLs differ. "The best hit of every source is guaranteed a place" never applies while `limit` (default 10) exceeds the number of sources (at most two per profile). Only an index would add a duplicate list, and 2c replaces the Notion list instead.
* **Fix:** "interleave each source's list by rank, up to `limit`", and drop two test cases.

### N-N2. The profile enum makes `list_sources`' no-argument mode redundant and puts every customer name into every conversation. Severity: Nit
* **Affected Scope:** 79, 364, 368, 511, 949-950
* **Rationale:** `z.enum([...profile names])` already shows every profile in every tool schema. Requiring `profile` on `list_sources` too removes the one exception the document repeats in three places, and makes C-N3 moot. If the customer list itself is confidential, the README should tell the user to choose neutral profile names: they appear in every Claude Desktop and Claude Code conversation, whichever customer it is about.

### Carried forward (not new, still unverified)
Stage 6 flagged that Atlassian scoped API tokens may have to call `api.atlassian.com/ex/confluence/<cloudId>` rather than the site `base_url` (284). No stage verified it, and the local context does not cover it. If true, the config needs a second address, and host matching (330-331) must keep using the site host for URLs while calls go to the gateway. Add it to the Phase 0 checks; `check` would show it on the first run.

---

**Not checked:** elicitation support in both clients; which part of a tool result (`structuredContent` or text) each client passes to the model; the scoped-token gateway; npm versions; the AI-credit cost of hosted search.

**Risk:** N-M1 and decision 2c narrow or reverse author decisions (CUJ 3; line 200, "hosted MCP server not used"). The author must sign off before those edits are applied.
