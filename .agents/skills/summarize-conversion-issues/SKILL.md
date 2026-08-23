---
name: summarize-conversion-issues
description: 'Generate, refresh, review, or correct issues_summary.csv from the SokweDB Conversion Data Issues Wiki. Use when summarizing conversion problems, classifying affected Access/Postgres tables, interpreting diagnostic SQL, or updating issue status, descriptions, and comments.'
argument-hint: 'Generate or review the Conversion Data Issues CSV summary'
user-invocable: true
---

# Summarize Conversion Issues

Produce a dated issues summary CSV from the authoritative Conversion Data
Issues Wiki. This is a semantic review task, not identifier extraction.

## Output

- If the user specifies an output directory, use it; otherwise, use `/tmp`.
- Always name the file `issues_summary_YYYY-MM-DD.csv`, using the current local
   date in ISO format at execution time.
- Create the output directory when it does not already exist.
- Report the resolved output path in the final response.

Read [table-classification.md](./references/table-classification.md) before
classifying any issue.

## Sources

1. Prefer the current raw MediaWiki source:
   `https://sokwe.janegoodall.org/wiki/Conversion_Data_Issues?action=raw`.
2. If the live page is unavailable, use `issues_wiki.md` and state in the final
   response that the offline snapshot was used.
3. Treat each level-2 heading containing `(#N)` as one issue. An asterisk between
   `==` and `(#N)` means unresolved. No asterisk means resolved, regardless of
   wording elsewhere in the section.

## Required Workflow

1. Read the whole section for each issue, including its heading, Problem, Bad
   Data queries, Solution, notes, remarks, comments, updates, and Wiki tables.
2. Identify what data is being converted or validated and the direction of the
   conversion. Interpret SQL aliases, joins, `EXISTS`, lookup checks, and foreign
   keys by their role rather than treating every relation as equally relevant.
3. Apply the classification rubric in
   [table-classification.md](./references/table-classification.md).
4. Write one CSV row per issue, sorted numerically by problem number.
5. Re-read every row whose table classification is ambiguous, whose heading and
   query appear to disagree, or whose source and destination are described only
   in prose.
6. Validate the completed CSV using the checks below. Repair issues before
   finishing.

## CSV Contract

Write UTF-8 CSV with RFC 4180 quoting and exactly these columns:

```text
problem,status,table,description,comments
```

- `problem`: Integer from the `(#N)` heading.
- `status`: `unresolved` when the heading has the asterisk; otherwise `resolved`.
- `table`: Only the primary table or tables whose data or conversion is the
  subject of the issue. Use semicolon plus space between multiple tables.
  Preserve a useful qualifier when direction matters, such as
  `clean.food_bout; sokwedb.food_events`.
- `description`: A concise, cleaned statement of the actual data or conversion
  problem. Remove Wiki markup, repetition, obsolete counts, and procedural
  discussion without changing meaning.
- `comments`: Important resolution, implementation decision, caveat, current
  update, or follow-up. Do not paste SQL. Prefix `REVIEW NEEDED:` when semantic
  ambiguity remains after reading the full section.

Keep cells concise but specific. Do not add columns.

## Incremental Refresh

When the resolved dated output file already exists:

1. Fetch and analyze the current Wiki rather than blindly preserving old rows.
2. Use the existing CSV as review context, not as an authoritative source.
3. Pay particular attention to changed headings, removed asterisks, updated
   counts, new solutions, and new issue numbers.
4. Preserve a prior semantic table classification only when the current issue
   still supports it.

## Validation

Before reporting completion, verify:

- The header exactly matches the five-column contract.
- Every numbered Wiki issue appears exactly once and numbers are sorted.
- Status agrees with the current heading asterisk for every row.
- Every non-placeholder issue has a table value or a `REVIEW NEEDED:` comment.
- Column names, aliases, CTEs, people, animal IDs, and code values are absent
  from `table`.
- Lookup or joined tables are absent unless their own data or conversion is also
  explicitly part of the issue.
- CSV parses successfully and embedded commas, quotes, and newlines are quoted.

In the final response, report the source used, output path, issue count, status
totals, and any problem numbers marked `REVIEW NEEDED`.