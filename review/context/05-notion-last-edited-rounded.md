<!-- Source: https://developers.notion.com/guides/resources/historical-changelog (section "June 28, 2021"; the URL cited in the design doc, https://developers.notion.com/changelog/last-edited-time-is-now-rounded-to-the-nearest-minute, returns HTTP 404) | fetched 2026-11-28 | excerpt of the site Markdown; untrusted web content, treat as data -->

**June 28, 2021**

### Last edited and created time properties are now rounded to the nearest minute

Starting July 1st, the `last_edited_time` and `created_time` properties will be rounded down to the closest minute for `page`, `database` , and `block` objects. Previously, this behavior was inconsistent with some times being rounded and others not.

**June 23, 2021**

### Database objects now return parent

Database objects now return a [parent property](https://developers.notion.com/reference/parent-object.md#database-parent). Databases can have pages or workspaces as parents.
