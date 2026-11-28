# Goldfish Review Report: Stage 7, Critic Review

**Target:** `docs/designs/documentation-aggregator.md` (FeatureRange, lines 1-761)
**Context:** 17 local copies of the design's cited sources in `review/context/`
**Standards:** `egm-design` and `egm-structural` used `feature-spec-standard`; `egm-style` had none.
**Dispatch:** direct, single pass (consolidated mode). Overlap with earlier stages is noted as "Also:". Full deduplication is in `consolidated_review_report.md`.

## Reviewer Status

| Reviewer | Status | Blocker | Major | Nit |
| --- | --- | --- | --- | --- |
| `egm-design` | completed | 1 | 9 | 9 |
| `egm-structural` | completed | 0 | 6 | 7 |
| `egm-style` | completed | 0 | 9 | 7 |

All required feature-spec sections are present (problem, goals and non-goals, architecture, alternatives, risks). Code fences close and table columns are consistent. The gaps are in content, heading levels and claims.

---

## Design Critic (`egm-design`)

### D-B1. The only control against cross-customer writes is one the server cannot enforce, and one click turns it off for every customer. Severity: Blocker
* **Affected Scope:** lines 51-54, 56-61, 63-70, 133-136, 186-190, 232, 507-522, 602-605, 687-688, 700, 753-754
* **Also:** Stage 5 zoom-out M7, inventive F1; Stage 6 M2, M7; style S-M4
* **Discrepancy:** The doc calls customer mixing "a confidentiality breach" (53-54), ships writes in release 1, and accepts injection-steered wrong-customer writes (63-70) with the client approval prompt as the only control. Annotations are hints (context 11, 71). Claude Desktop ("Allow always") and Claude Code ("don't ask again") let the user approve a tool permanently. With one `add_comment`, one `update_page` and one `create_page` shared by all customers, one permanent approval removes the check for every customer at once. Under Alternatives D and E it would cover one customer only. The README safety rules (1011-1013) don't warn about this. The proposed guard keys on "the same session", but MCP 2026-07-28 "is stateless and has no protocol-level sessions" (context 10, 527-531), and Claude Desktop shares one process across conversations (232). As written, the guard cannot be built.
* **Recommendation:** Settle this before the write tools are built, and pick one control that a user, not the model, must satisfy: (a) the server confirms every write through MCP elicitation, showing profile and page title, and refuses if the client cannot elicit; or (b) a start-up flag `serve --write-profile <name>`, so each process writes to one customer only. At minimum, state in Risks and the README that permanent approval or auto-accept on write tools removes the only control, for all customers.

### D-M1. No Markdown version is set, and Notion is retiring the default on every API version. Severity: Major
* **Affected Scope:** lines 426-429, 481, 495-496, 500, 704
* **Also:** Stage 5 zoom-out M3
* **Discrepancy:** The Markdown endpoints default to deprecated `v1`, which Notion will retire "on every Notion-Version about three months after" the next version ships (context 04, 40; context 03, 133-137). Pinning `Notion-Version` (704) doesn't help. When the format changes, every Notion version hash changes, and every pending update gets a false conflict.
* **Recommendation:** Send `markdown_version: "v2"` on GET and PATCH `/markdown`, `POST /v1/pages` and `POST /v1/comments`. Correct the API-changes row.

### D-M2. The Notion version hash includes signed file URLs, so unchanged pages with images or files are refused. Severity: Major
* **Affected Scope:** lines 318, 490-499, 702
* **Also:** Stage 5 zoom-out M4
* **Recommendation:** Normalise the Markdown before hashing (strip query strings from file URLs). Test: fetch a page with an image twice and expect the same version.

### D-M3. CUJ 3's recovery path can overwrite the colleague's edit. Severity: Major
* **Affected Scope:** lines 165-169, 441-442, 463-464, 703
* **Also:** Stage 5 inventive F3 (the refusal loop). This finding adds the overwrite path.
* **Discrepancy:** The refusal returns the current version (169, 464), and the cache is cleared only by a write (442). After a refusal, `fetch` can return cached old content. The model can then call `update_page` with the version it just read in the refusal ("8") and content based on version 7, and the check passes. Confluence versions are integers, so they can also be guessed. Reusing the cached version instead causes a refusal loop until the entry expires.
* **Recommendation:** Don't put the current version in the refusal; say "fetch the page again". Clear the cache on any version refusal or 409. A firmer rule: refuse an `expectedVersion` that `fetch` never returned (a per-process set of ref/version pairs). Simplest: drop the cache, since fetch is 1-2 requests and one user needs no cache for rate limits.

### D-M4. The `query` space limit can be bypassed with `OR`, and `spaces` is no boundary for other tools. Severity: Major
* **Affected Scope:** lines 287, 330-331, 446-449 (impl 902)
* **Also:** Stage 5 zoom-out M6; Stage 6 M3, M4
* **Recommendation:** Build `(<cql>) AND space IN (...)`, reject or split off `ORDER BY`, and test with `OR`. Either state that `spaces` is only a search filter, or enforce it everywhere by checking the page's `spaceId` (returned by the v2 GET).

### D-M5. `replace` can destroy content on both backends; the checks are narrower than the goal. Severity: Major
* **Affected Scope:** lines 101-103, 484-487, 495-496, 601-605, 701
* **Also:** Stage 5 inventive F2; style S-M3
* **Discrepancy:** Confluence replace is refused only for `<ac:structured-macro` and `<ac:layout`. It still drops images (`<ac:image>`, `<ri:attachment>`), page and user links (`<ac:link>`), task lists, and `<ac:inline-comment-marker>` (orphaning inline comments). Notion replace has no check: `<unknown>` blocks (context 04, 127, 133-141) and comments on replaced blocks are lost. Notion only protects child pages and databases (context 04, 554). Alternative C was rejected on the strength of these protections (602-605).
* **Recommendation:** Confluence: refuse replace when the body holds any `ac:` or `ri:` element (one regex, not a list). Notion: refuse replace when the Markdown contains `<unknown` or the response has `truncated: true`. Name the recovery path (version history, page history) in risk row 701.

### D-M6. Two retry layers, timeouts that cannot hold them, and unsafe handling of write errors. Severity: Major
* **Affected Scope:** lines 94-95, 241, 412-414, 526-533, 646, 669-671 (impl 845, 874-876)
* **Also:** Stage 5 zoom-out M5, inventive F5; style S-M8
* **Discrepancy:** The Notion SDK already retries 429/529 for up to 60 s (context 02, 65). The design adds a second retry. Neither wait fits the 5-second per-source timeout or the 6-second goal. "Capped at 10 seconds" is undefined when `Retry-After` is longer: Notion's per-workspace limit can exceed a minute (context 02, 32), and Atlassian's example is 1847 s (context 07, 620). Notion's per-workspace limit, shared with other integrations, isn't mentioned. The Confluence 100 ms has no published basis (context 07, 338-340). **New:** Notion can save a write and still return 503, and says not to repeat it (context 02, 213-239). The design doesn't handle this, so the model may retry and duplicate appends or pages.
* **Recommendation:** One retry layer. Fail at once when `Retry-After` exceeds the time left, and pause the source queue. Turn a write 503 into "may have been saved; fetch before retrying", and use `committed_resource_id` for `create_page`. Call the Confluence spacing an estimate.

### D-M7. Weak Notion search is a core problem, release 1 doesn't fix it, and the fallback index is thinly specified. Severity: Major
* **Affected Scope:** lines 48-50, 90-93, 122-125, 538-553, 664-668, 699
* **Also:** Stage 5 zoom-out B1, M2; Stage 6 M1, M6
* **Discrepancy:** (a) Sync lists Notion pages through search, which Notion says is not an inventory and can return `request_status: incomplete` (context 01, 11, 260-271). (b) Deleted, archived or unshared pages are never removed, so content a customer withdrew stays searchable on the laptop. (c) CQL `lastmodified` works to the minute in the configured time zone (context 06, 1030-1039), so a strict `>` misses boundary-minute edits. (d) The Security requirement (664-668) doesn't cover customer content at rest in Postgres: protection, retention, deletion when an engagement ends. Phase 0 is not defined in the feature part.
* **Recommendation:** Either bring the index into release 1 with a full spec (periodic full re-crawl, `>=` with overlap, `request_status` check, storage and retention rules), or narrow Problem 3 and the Notion search goal. Define Phase 0 here.

### D-M8. The alternatives overstate the tool-count cost and skip a workable version of Alternative B. Severity: Major
* **Affected Scope:** lines 39-43, 557-589, 699
* **Also:** Stage 5 zoom-out M1, inventive F4
* **Recommendation:** Correct the tool counts for selected-tool connections (context 13, 31, 186-198; context 15, 61-65). Add the probe-filtered variant of B (owner token for search, `probe()` with the integration token to filter, REST for fetch and writes) with its concrete costs, or adopt it as the Phase 0 fallback. Verify that an owner-created MCP token gives a selected-tool connection.

### D-M9. Read tools are an unprompted channel into another customer's tenant, and reads are not logged. Severity: Major
* **Affected Scope:** lines 369-372, 377-381, 503-505, 685-693 (impl 949)
* **Also:** Stage 5 zoom-out M7
* **Discrepancy:** `search`, `fetch` and `query` are read-only, so clients usually run them without asking. Injected text in A's page can make the model call `search(profile: customer-b, query: "<A's text>")` or put A's text into `cql`, sending A's content to B's tenant (context 11, 39). Threat row 688 counts "outbound calls go only to the named profile" as a control, but that is exactly this channel. The audit log covers writes only.
* **Recommendation:** Add the channel to the Threats and Risks tables. Log every tool call per profile without content: tool, profile, ref, query length and hash, and for writes the new version and a SHA-256 of the written Markdown. Apply the D-B1 control to free-text reads that follow a read from another profile.

### Design Nits
* **D-N1. The untrusted-content markers can be forged** (438-440, 687; impl 859-861). They are fixed strings, so a page can contain the end marker and a fake header. Use a random per-response value in both markers and escape marker-like lines.
* **D-N2. Some citations and "pinned" claims are inaccurate** (704, 705, 722, 731). The line 731 link returns 404. Context 09 neither identifies the replier as staff nor says "until a v2 equivalent exists". "SDK version pinned" is wrong, because the plan uses caret ranges (impl 777) and only the lockfile pins.
* **D-N3. Keychain, `env:` and redaction gaps** (104-105, 295-298, 534-536, 664, 690-691). Items created without `-T` may be readable by any process running as the user via `/usr/bin/security` (verify). There is no "local process or dependency compromise" threat row. `env:` lets a token sit in `claude_desktop_config.json`. Redaction misses the base64(`email:token`) Basic-auth form. Fixes: document the limit or use `-T ""`, refuse `env:` in `serve` without a test flag, redact base64 too.
* **D-N4. `Doc.truncated` means two things** (319, 428-429, 435-437): Notion's "blocks missing" (size or permissions, context 03, 39) and maxChars chunking. Split into `sourceTruncated` and `nextOffset`.
* **D-N5. `query` takes a database id, but Notion queries data sources** (305, 372, 446-447). Since 2025-09-03 they differ (context 14, 49-73). Specify the mapping or rename the input. Also: Stage 6 M5.
* **D-N6. Confluence blog posts, folders and other URL forms are half supported** (330-331, 409, 430, 443-445). Blog posts are searched but fetched through `/pages/<id>`. `browse` misses folder children. Short links and `?pageId=` URLs get a misleading "outside profile" error. Also: Stage 6 N6.
* **D-N7. The Notion race window is about a second, not milliseconds** (497-499, 702): two re-read requests plus the write, each 120 ms or more apart. For `replace`, a lost race is a full overwrite. Also: style S-M6.
* **D-N8. Rejections are attributed to the author without a link; Alternative F is a preference** (196-203, 571-657). Its pro (Python Confluence libraries) is unanswered although the design writes its own client. Also: structural T-M4.
* **D-N9. Validation misses two profiles pointing at the same tenant** (292-294). Reject duplicate `base_url`s, and have `check` compare workspace ids from `/v1/users/me`. Also: Stage 5 zoom-out N4.

**Checked by this reviewer and found accurate:** Notion title-only search, the 600-per-minute and 3-per-second figures, the 2021 timestamp rounding, API-token traffic staying on burst limits, Rovo admin enablement and credits, the local Notion server's status, the Confluence atomic version check, and the `marked` void-element handling (impl 854-856).

---

## Structural Validator (`egm-structural`)

### T-M1. "Additional Resources" and "Future Improvements" sit under Non-Functional Requirements. Severity: Major
* **Affected Scope:** lines 707-758 (H3 at 709, 751)
* **Recommendation:** Promote both to H2.

### T-M2. "Changes from the original plan" is called a section but is a bold label. Severity: Major
* **Affected Scope:** lines 26-27, 711, 725
* **Recommendation:** Make `### Changes from the original plan` and `### Sources` headings under `## Additional Resources`, and link to them from 26-27.

### T-M3. Risks are buried and accepted limits are scattered; two limits are never stated. Severity: Major
* **Affected Scope:** lines 63-70, 104-105, 295-298, 441, 497-499, 677, 695
* **Discrepancy:** The standard requires explicit constraints, failure modes, security and scale limits. Risks is an H3 under NFRs. The wrong-profile risk is a run-in paragraph in the Problem section (63-70), and the Notion race is in "Writing" (497-499). Never stated: **macOS only** (Keychain via `security`, yet Non-Goals says only "one user, one laptop"), and **no ceilings** on profiles, sources or cache size.
* **Recommendation:** Create `## Risks and Limits` (H2) holding "Threats and controls", "Risks" and a new "Limits and accepted constraints" list: macOS only, title-only Notion search, Notion race window, wrong-profile write, single user, and any ceilings. Back-reference it from 63-70 and 497-499.

### T-M4. Every rejection is attributed to the author without a link, against the standard's Alternatives Rule. Severity: Major
* **Affected Scope:** lines 198-203, 571, 587, 602, 621, 635, 645-647, 715-723
* **Recommendation:** Drop "Rejected by author:" and let each trade-off carry the rejection, or link decisions to an issue, PR or commit. Rewrite F to lead with the concrete trade-off. Unify the Source and "Decided by" columns. The reviewer notes that a literal reading of the standard's "must not" could raise this to Blocker.

### T-M5. "Phase 0" and "item 31" point into the out-of-scope plan. Severity: Major
* **Affected Scope:** lines 93, 123, 203, 540, 699, 723, 755
* **Also:** Stage 6 M1
* **Recommendation:** Define Phase 0 next to the search target (90-93). Replace "(item 31)" at 699 with a link.

### T-M6. The only source for the Notion version format is a dead link. Severity: Major
* **Affected Scope:** line 731 (supports 490-499, 722)
* **Recommendation:** Cite the historical changelog (28 June 2021), inline at 490 or 722 as well.

### Structural Nits
* **T-N1.** Horizontal rules appear at only four places (7, 660, 707, 760). Use one before every H2, or keep only 7 and 760.
* **T-N2.** Inline code spans break across lines (295-296, 443-445, 446-447), which hurts copy-paste and grep.
* **T-N3.** Heading names differ from the standard's terms (33, 192, 695). Renaming is optional.
* **T-N4.** Only four body claims link inline (681, 691, 704, 705). Link the 600-per-minute figure, burst limits, Rovo credits, hosted-token reach and repo status inline. The line 749 source is unused.
* **T-N5.** Two decision tables (194-203, 713-723) plus the Overview (24-31) repeat six decisions. Keep one.
* **T-N6.** Performance and secrets requirements appear in both Goals and NFRs (94-95 vs 669-671; 104-105 vs 664-665).
* **T-N7.** The cross-profile guard is both an Open Question and a Future Improvement. The Postgres index is both a conditional part of release 1 and a Future Improvement.

---

## Technical Copy Editor (`egm-style`)

### S-M1. The tool count contradicts itself. Severity: Major
* **Affected Scope:** lines 15-17 vs 74-78, 238
* **Also:** Stage 6 N12
* **Rewrite (15-18):** "The server exposes at most eight tools (five read, three write), whatever the number of profiles or backends, and routes each call through an adapter to the Notion workspace or Confluence site of the named profile."

### S-M2. "Never fails the whole call" is false for single-source profiles. Severity: Major
* **Affected Scope:** line 89 vs 413-414, 271
* **Rewrite (89):** "A failing source does not fail the call while another source in the profile answers; the call fails only when every source fails."

### S-M3. The macro refusal differs between the goal and the rule. Severity: Major
* **Affected Scope:** lines 101-103 vs 486-487; also 465, 605, 701
* **Discrepancy:** The goal refuses replace only for "macros that Markdown cannot carry". The rule refuses any macro or layout, including code, panel and expand macros that `fetch` converts. Tests written from each would disagree. Pick one and align 465, 605 and 701. Also: D-M5.

### S-M4. The approval prompt is stated as a guarantee. Severity: Major
* **Affected Scope:** lines 60-61, 68-69, 157-158, 519-521, 604, 687, 700
* **Also:** D-B1
* **Rewrites:** (60-61) "each write is logged, and the client asks the user to approve it unless the user has allowed that tool permanently." (687) "Write tools are annotated as writes. Whether the client shows an approval prompt, with the `profile` argument, depends on the client and on the user's permission setting for each tool." Add to Rollout (672-674): "keep `create_page`, `update_page` and `add_comment` on ask-every-time. Allowing them permanently removes the only check on which profile a write targets."

### S-M5. Detective and integrity controls are listed as protection against injected writes. Severity: Major
* **Affected Scope:** lines 602-605
* **Rewrite:** "The remaining preventive control is the client's approval prompt. The audit log records each write after the fact. The version check and the macro refusal limit damage to existing content; they do not block an injected write."

### S-M6. The Notion overwrite window is understated, and the risk rating mixes impact with likelihood. Severity: Major
* **Affected Scope:** lines 497-499, 702
* **Also:** D-N7
* **Recommendation:** State the window as "at least one 120 ms queue gap plus one round trip". Rate row 702 "Impact: High (a colleague's edit is lost); Likelihood: Low", or add a Likelihood column.

### S-M7. "So this check is atomic" claims too much and cites nothing. Severity: Major
* **Affected Scope:** lines 487-489
* **Rewrite:** "Confluence rejects a PUT whose version number is not the current version + 1, so an edit saved between the read and the write makes the update fail instead of being overwritten." Add the Confluence v2 update-page reference to Sources. (`egm-design` found this behaviour matches the sources; the problem is the wording and the missing citation.)

### S-M8. "Under its documented rate limit" is unsupported for Confluence. Severity: Major
* **Affected Scope:** lines 529, 669-671
* **Also:** D-M6
* **Rewrite (669-671):** "...Confluence publishes no numeric burst limit for API-token traffic; the 100 ms spacing is a starting value, and HTTP 429 handling covers overruns."

### S-M9. The cited source does not say what line 704 attributes to it. Severity: Major
* **Affected Scope:** line 704
* **Also:** Stage 5 zoom-out N6, D-N2
* **Rewrite:** "a reply in the Atlassian Community thread on v1 versus v2 states 'There are no plans to deprecate this endpoint.'" Add "staff" only if confirmed.

### Style Nits
* **S-N1. Subjective or informal wording.** 26 "the author's later decisions won"; 27, 98 "from day one"; 48 "Notion's public search is weak" (say "matches titles only"); 56 "small"; 86 "honest coverage"; 136 "get in the way of"; 381 "in so many words"; 431-432 "a small set of rules"; 563 "Working in a day"; 641-644 "easy", "Mature", "main advantage is gone"; 705 "barely affected"; 757-758 "turns out low".
* **S-N2. Claims without evidence or broader than their source.** 46-47 "which it does inconsistently"; 40, 565 "18 or more tools" (uncited); 49-50 "exists only behind" (say Notion offers content search via hosted `notion-search`, not REST); 82 "Verified by automated tests" while Status is Proposed; 655 "no longer monitors" is broader than context 14; 343-344 "never know which vendor" contradicts the vendor-specific `query` input.
* **S-N3. A speculative caveat sits in Non-Goals** (124-125). Move it to Risks row 699.
* **S-N4. Terms undefined or inconsistent.** Author vs user; source vs backend (source never defined); refs (81, defined at 325); Phase 0; three names for the server (Documentation Aggregator, `kb-aggregator`, `kb`); "config warning" (202); the meaning of "Author, while drafting" vs dated entries vs "Design". Also: Stage 6 N1, N2, N8, N9, N11.
* **S-N5. Redundant text.** The "In short" sentence (27-31) repeats the tables. The "Rejected by author:" prefix appears seven times. The NFR (664) and goal (104-105) omit the `env:` fallback.
* **S-N6. Small logic slips.** 83-85: results cannot appear in an approval prompt. 96-97: "any page" claims too much and the header omits the profile. 94-95: "when every source answers" leaves the timeout case unbounded. 69-70 vs 133: "accepted" yet still an open question. 135-136: only refusing, not flagging, stops the injection. 597-599: the Alternative C pro holds for option A only. 690: setup steps written as design facts.
* **S-N7. Structure and sources.** Same as T-M1, T-M2 and T-M6. Lines 742 and 749 cite sources never used in the body.

**Not checked by these reviewers:** lines 762 onward (out of scope), the MCP 2026-07-28 changelog (no local copy), current Claude Desktop and Code approval UI (general knowledge only), and whether Notion signed URLs change between reads (implied, not proven).
