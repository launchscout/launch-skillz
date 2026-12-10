---
name: writing
description: Guidelines for the prose that ships with code (comments, module and function docs, names, markdown, PR titles and descriptions) and for code concision. Use when writing or reviewing any of these, or when another skill says to apply the writing guidelines.
---

# Writing and concision

A comment must help a reader understand the code faster than the code alone.
Every comment adds surface area for misreading and merge conflicts, so it has to
earn its place. Apply these guidelines while writing, not only in review.

## Comments and docs

- Don't write comments that restate the code.
- Comment on why code exists or what is counterintuitive about it. State it
  briefly and directly, in active voice.
- Write intent and instructions, not definitions: "Don't commit the cache
  version; calculate it at deploy" over "The cache version is the covered files'
  digest, with nothing committed".
- Write full sentences. Don't drop verbs and articles, chain clauses with colons
  and semicolons, or stack possessives ("the details of their lines' receipts").
- When a comment compensates for a vague name, rename instead.
- Module and function docs explain why the module exists, how callers use it
  (call sequence, common cases), and domain context such as what status values
  mean. Don't retell the implementation. Lead with domain language and mention
  tables, fields, and joins only as supporting context.

## Names and code

- Keep names as short as possible while still removing the need for a comment.
  Avoid sentence names like `run_report_on_tuesday_for_admin`. Well-named
  single-use helpers are fine.
- Prefer pipelines or chained calls over single-use intermediate variables.
- Keep defensive code (impossible nil checks, log-and-continue catch-alls,
  fallback defaults) at system boundaries.

## PR title and description

- Write the title like a semantic commit subject: imperative mood, completing
  "If this PR arrived in production it would ___". "Cleanup" or "CI" is fine
  only for a short diff.
- Open the description with an executive summary of why the PR exists and what
  it does, in a couple of paragraphs of 3-4 sentences each, like the body of a
  semantic commit message. Add deeper detail only for deeply technical or novel
  PRs. Don't add section headers, bullet walls, or a file-by-file retelling of
  the diff.

## Examples

Bad:

    # Orders read whole: those of the last year. Older ones are read only
    # for the accounts with open invoices and no payment on them.
    @recent_days 365

Good: no comment. The name and value explain themselves.

Bad:

    A hold is a `stock_hold_tbl` row of an `order_line_tbl` line with a SKU,
    whose order is in `order_tbl` (the reports' INNER JOINs); its id is
    `order_id-line_item-sku`. Active while its status is `A`, released once
    it is `R`.

Good:

    A hold reserves stock for an order line. It's recorded in the
    stock_hold_tbl and order_line_tbl tables. Status `A` means active; `R`
    means released.

Good PR title and description:

    Calculate the restart cache version at deploy

    The committed cache version drifted whenever a covered file changed
    without someone bumping it, so restarts served stale caches. This PR
    stops committing the version. The deploy step now digests the covered
    files and uses that as the version.

    A deploy fails if the digest can't be computed, rather than falling back
    to a stale version. Nothing changes for local development.

## Checking your own work or reviewing a change

Check every added comment, doc, name, and line of prose, plus the PR title and
description. Report one finding per location, even when the same problem
repeats; never cap the count or write "and similar elsewhere". Quote the
offending text and propose a rewrite for each.
