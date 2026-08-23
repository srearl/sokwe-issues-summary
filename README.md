The workflow fetches the live Wiki automatically. You only need issues_wiki.md (a copy and paste of the wiki in edit mode) as an offline fallback.

Sample prompt using the default `/tmp/issues_summary_YYYY-MM-DD.csv` output:

Use the Conversion Issue Summarizer to generate a summary from the live Conversion Data Issues Wiki. Analyze each complete issue, including diagnostic SQL and conversion context. Include only primary source, destination, or genuine co-subject tables. Flag unresolved ambiguity with REVIEW NEEDED: in comments.

To choose the output directory, include it in the prompt, for example:

Generate the Conversion Data Issues summary and write it to the ./reports directory.

The filename is always `issues_summary_YYYY-MM-DD.csv`, using the current local
date when the summary is generated.

For updates:

Refresh the summary from the live Wiki. Reassess changed issues semantically rather than preserving old classifications automatically. Use the default dated output path and report issue counts, status totals, and any rows requiring review.