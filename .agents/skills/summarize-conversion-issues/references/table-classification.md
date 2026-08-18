# Table Classification Rubric

The `table` column answers:

> Which database table's data or conversion must a reader investigate to
> understand and resolve this issue?

It does not list every relation, field, identifier, or constraint mentioned.

## Classification Steps

For each issue, write a one-sentence internal assessment before filling the CSV:

```text
This issue concerns converting/validating [subject data] from [source table]
to/against [destination or target table]; [other relations] only provide context.
```

Then classify relations by role:

- **Primary source**: The table containing the problematic rows or values.
  Include it.
- **Conversion destination**: The table receiving those rows when the issue is
  specifically about mapping, loading, or loss between designs. Include it.
- **Co-subject**: A second table whose own data must be reconciled with the first,
  such as contradictory records across two observational tables. Include it.
- **Reference/lookup**: Used only to test validity, existence, allowed codes, or a
  foreign key. Exclude it unless the issue also says its data/design is wrong.
- **Context/join**: Supplies dates, sex, community, identity, or other facts used
  to detect bad rows. Exclude it unless its data is itself under dispute.
- **CTE/alias/view helper**: Query mechanics rather than the subject. Exclude it.
- **Column/code/person/animal ID**: Never a table. Exclude it.

## Evidence Priority

Use evidence in this order, resolving conflicts through the full section:

1. Explicit conversion statement such as "convert A to B" or "loaded into B".
2. Problem prose identifying where the bad rows or values live.
3. Solution prose describing which table is changed or redesigned.
4. Diagnostic query: identify the outer row set being reported, then determine
   whether joined relations are co-subjects or merely evidence.
5. Heading shorthand.

The first table after `FROM` is often the primary source, but this is evidence,
not a rule. Subqueries and joins commonly identify reference data only.

## Diagnostic Query Reading

- `FROM subject WHERE NOT EXISTS (SELECT ... FROM reference ...)` usually means
  only `subject` belongs in the table column.
- `FROM subject JOIN biography ... WHERE date outside study window` usually means
  `biography` supplies validation context; include only `subject` unless the issue
  explicitly disputes biography dates too.
- A query comparing values from two operational tables may make both co-subjects
  when the issue asks which source is correct.
- A lookup relation defining allowed codes is normally excluded. Include it only
  when the lookup's contents, conflation, duplicates, or conversion are the
  actual problem.
- A destination absent from SQL may still be required when prose describes the
  source-to-target conversion.

## Canonical Examples

### Issue 22

The issue reports `BIOGRAPHY_LOG` rows whose chimp ID is absent from `BIOGRAPHY`.
`BIOGRAPHY` is an existence check, not the problematic row source. The converted
name `BIOGRAPHY_UPDATE_LOG` and `chimp_id` column do not create additional table
subjects unless the section explicitly frames the destination mapping as faulty.

```text
table: BIOGRAPHY_LOG
```

### Issue 90

The issue concerns conversion of source food-bout rows into the new event design.
Food-part columns and lookup tables explain why mapping fails but are not all
primary table subjects.

```text
table: clean.food_bout; sokwedb.food_events
```

### Existence Validation

For `AGGRESSION_EVENT` rows whose participant IDs do not exist in `BIOGRAPHY`,
the default classification is:

```text
table: AGGRESSION_EVENT
```

Include `BIOGRAPHY` only if the section says the biography records themselves
are missing incorrectly or must be changed as part of the resolution.

## Ambiguity

Do not manufacture certainty. If multiple interpretations remain plausible after
reading the entire issue:

1. Choose the narrowest classification directly supported by the text.
2. Prefix the comments cell with `REVIEW NEEDED:`.
3. Briefly state the unresolved choice, for example whether a joined table is a
   co-subject or merely validation context.