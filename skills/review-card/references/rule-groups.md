# General review rule groups

Each level-two heading defines a focused pass. Review all groups, recording those
that do not apply. Priority guides attention; severity depends on actual impact.

## Correctness and contracts
Priority: high

Trace changed behavior and its callers. Check boundary values, null/false/empty
distinctions, ordering, concurrency, state transitions, and backwards compatibility.
Look for unmet acceptance criteria and incorrect assumptions about dependency
contracts. Do not infer correctness solely from a happy-path test.

## Authorization and data safety
Priority: critical

Check server-side authorization, per-resource ownership, tenant scoping, unsafe
input handling, information leakage, secret exposure, and destructive operations.
Scope parameters must actually restrict reads and writes. UI visibility alone is
not access control. Show an attainable failure path for a security finding.

## Testing strategy
Priority: high

Check behavior coverage, regression cases, and useful failure assertions. Prefer
tests at the owning layer, minimal browser coverage for main flows, and realistic
external fakes. Flag brittle implementation coupling and missing meaningful cases
when their impact is concrete; do not demand coverage of every private helper.

## Code organization
Priority: medium

Check domain boundaries, cohesive interfaces, transport/presentation concerns,
configuration access, and unnecessary abstractions. Keep job handlers focused on
adapting the job contract to domain operations. Respect the project's architecture.

## Database and performance
Priority: high

Check repeated queries/N+1 patterns, unbounded work, transaction boundaries,
indexes and query predicates, data integrity, migration compatibility and locking.
Point-in-time migrations should not depend on evolving application behavior.
Account for the actual database and deployment model rather than prescribing a
database-specific index strategy everywhere.

## API and integration behavior
Priority: high

Check request/response contracts, status codes, useful errors, timeouts, retries,
idempotency, pagination, and external-service failure behavior. Ensure retries do
not duplicate side effects. Keep versioning proportionate to real compatibility needs.

## UI and asynchronous state
Priority: high

Check loading/error/empty states, accessible controls, subscriptions and cleanup,
stale derived state, race conditions, and effects intended only for the initiating
user. Reload shared data through the appropriate authorization boundary. Apply
only to UI/event-driven changes.

## Error handling and observability
Priority: medium

Check expected failures at boundaries, misleading blanket exception handling,
partial batch results, and actionable logs. Avoid swallowing failures or logging
sensitive data. Do not require a new logging framework without a demonstrated need.

## Code quality
Priority: medium

Check names and control flow that obscure behavior, inconsistent canonical values,
unnecessarily large interfaces, and comments that contradict the implementation.
Flag these only when they cause a concrete maintenance or correctness problem;
omit formatting and subjective style preferences.

## Writing and concision
Priority: medium
Findings: every instance

Review the prose the change adds: comments, module and function docs, markdown,
names, and the PR title and description. Also check code concision. A comment
must help a reader understand the code faster than the code alone. Every comment
adds surface area for misreading and merge conflicts, so it has to earn its place.

- Drop comments that restate the code.
- Keep comments that explain why code exists or what is counterintuitive about
  it, stated briefly and directly, in active voice.
- Write intent and instructions, not definitions: "Don't commit the cache
  version; calculate it at deploy" over "The cache version is the covered files'
  digest, with nothing committed".
- Flag unreadable prose: dropped verbs and articles, clauses chained with colons
  and semicolons, stacked possessives ("the details of their lines' receipts").
- Replace a comment that compensates for a vague name with a better name.
- Module and function docs explain why the module exists, how callers use it
  (call sequence, common cases), and domain context such as what status values
  mean. They do not retell the implementation. Lead with domain language and
  mention tables, fields, and joins only as supporting context.
- Keep names as short as possible while still removing the need for a comment.
  Flag sentence names like `run_report_on_tuesday_for_admin`. Well-named
  single-use helpers are fine.
- Prefer pipelines or chained calls over single-use intermediate variables.
- Keep defensive code (impossible nil checks, log-and-continue catch-alls,
  fallback defaults) at system boundaries.
- Write the PR title like a semantic commit subject: imperative mood, completing
  "If this PR arrived in production it would ___". "Cleanup" or "CI" is fine
  only for a short diff.
- Open the PR description with an executive summary of why the PR exists and
  what it does, in a couple of paragraphs of 3-4 sentences each, like the body
  of a semantic commit message. Add deeper detail only for deeply technical or
  novel PRs. Flag section headers, bullet walls, or a file-by-file retelling of
  the diff beyond the summary.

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

Quote the offending text and propose a rewrite for every finding.
