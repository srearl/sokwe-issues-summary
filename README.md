The workflow fetches the live Wiki automatically. You only need issues_wiki.md (a copy and paste of the wiki in edit mode) as an offline fallback.

Sample prompt:

Use the Conversion Issue Summarizer to generate issues_summary.csv from the live Conversion Data Issues Wiki. Analyze each complete issue, including diagnostic SQL and conversion context. Include only primary source, destination, or genuine co-subject tables. Flag unresolved ambiguity with REVIEW NEEDED: in comments.

For updates:

Refresh issues_summary.csv from the live Wiki. Reassess changed issues semantically rather than preserving old classifications automatically. Report issue counts, status totals, and any rows requiring review.