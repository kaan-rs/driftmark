# Driftmark roadmap

Work through the milestones in order. Each one ends with a reproducible demonstration.

## 1. Compare two local pages

- [ ] Preserve headings in DOM order, including duplicate and empty headings.
- [ ] Record title, description and image alternatives without losing missing values.
- [ ] Compare the [paired fixtures](fixtures) and produce a deterministic text diff.
- [ ] Return an empty diff for identical input and a useful error for unreadable files.

## 2. Compare snapshots across a migration

- [ ] Define versioned snapshots with original URLs and explicit old-to-new page mappings.
- [ ] Compare canonical URLs, robots directives, internal links and redirects.
- [ ] Explain loops, broken chains and unmapped pages in a stable JSON report.
- [ ] Keep reviewed changes separate from unresolved findings.

## 3. Collect snapshots responsibly

- [ ] Make allowed origins, request budgets and crawl limits explicit.
- [ ] Respect robots rules, constrain redirects and bound memory and concurrency.
- [ ] Resume interrupted runs without losing completed work.
- [ ] Verify recovery against a local test server with recorded request counts.
