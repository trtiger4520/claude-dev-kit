# Calibration

The numbers here are defaults. A written project convention replaces any of them.

## Scale tier

Source lines set the tier. Count tracked source only, without generated code, migrations, and tests. Contributors and deployables move the tier one step, and only when both point the same way. State the measured numbers in the report.

| Tier | Source lines | Active contributors | Deployables |
| --- | --- | --- | --- |
| Small | under about 10,000 | 1-2 | one |
| Medium | about 10,000-100,000 | 3-8 | one or a few |
| Large | over about 100,000 | more than 8 | several sharing code |

Block adjustment, for `Should` only:

- A source directory among the most-changed in the last six months is judged one tier stricter
- A block untouched for a year is judged one tier looser: stable code that nobody edits does not earn a refactor. Skip this in a repository younger than a year

## Finding tiers

- **Must**: fails, loses data, or exhausts resources, whatever the project's size — concurrency, unbounded memory, transaction integrity, and the lifetime of processes, files, and connections. Requires a concrete trigger: the data volume, request rate, interleaving, or ordinary event (a restart, a dropped connection, a client disconnect) that breaks it. Realistic means the trigger is ordinary, not that it is frequent: a rare failure that does not heal itself still qualifies. No trigger, no `Must`
- **Should**: a maintainability cost at this scale, per the table below. Requires the cost today and a concrete fix. An unsafe construct with no trigger today is also a `Should` when the next ordinary change would trip it; name that change
- **Discuss**: both options are defensible at this scale and the choice is the team's. Lay out what each costs and what would settle it; give no verdict

When a reference assigns a pattern its own tier, that wins over these definitions.

## Scale table

"Report" means report as `Should`.

| Pattern | Small | Medium | Large |
| --- | --- | --- | --- |
| Endpoint or controller queries the database directly | Accept | Report when business rules are mixed in or the same query appears 3+ times | Report, unless vertical slice or transaction script is the project's style |
| Business rules inside a controller or UI component | Accept under the size thresholds | Report when a second caller needs the rule | Report |
| Interface or base class with one implementation | Report, unless a test substitutes it or it wraps an external system | Same exceptions; also accept at a module boundary | Accept at module boundaries and around external systems; report elsewhere when nothing substitutes it |
| Repository or service layer that only forwards calls | Report | Report | Accept when it holds loading rules or hides a second store |
| Mediator, CQRS, or event pipeline around plain CRUD | Report | Report unless its behaviors (validation, transaction, logging) are really used | Discuss |
| A one-field change edits 5+ files across layers | Report | Discuss | Accept |
| Front-end state passed through 3+ component levels | Accept | Report | Report |
| Shared `Common` / `Utils` grab-bag | Accept | Report when it couples unrelated features | Report |
| Same logic in 3+ places, or in 2 that are large or diverged | Report | Report | Report |

An external system is anything outside the process that tests cannot run against: a network service, a third-party API, and the file system or clock when tests substitute them.

An over-abstraction applied to most of the project by habit (an interface per service for dependency injection) is one `Discuss` with a count, not one finding per file. The table applies to the isolated cases: an abstraction that its own siblings do without.

Never recommend an abstraction for a future that has not arrived: no new interface, layer, or generic unless a second implementation or caller exists today.

## Thresholds

A threshold hit is a reason to read, not a finding. It becomes one only when a piece can be named, extracted, and given a name that says what it does, and extracting it would save something today. Otherwise it goes under Accepted.

| Measure | Look when |
| --- | --- |
| Function or method | over 50 lines |
| File, class, or component | over 400 lines; for a single-file component count the script block only |
| Nesting | deeper than 3 levels |
| Parameters, or constructor dependencies | more than 5, not counting loggers, options, and clocks |
| Duplication | 3+ copies of about 6+ lines, or of one business rule at any length |

Two copies are a finding in two cases only:

- **Large**: each copy is about 200 lines or more and most of it is the same (an add form and an edit form, two near-identical stores)
- **Diverged**: both implement one rule and already disagree — a fix or a condition landed in one and not the other. Cite the lines where they differ and say which behavior is intended, or that this is unknown

Any other pair is left alone until a third copy appears.

Long but linear code is not a finding: mapping, configuration, registration, lookup tables, entity configuration.

When most units of one kind exceed a threshold (handlers in a CQRS project, page components), the threshold says nothing about them. Report the outliers instead: the largest few and the ones that churn.

## Comments

Report, as one `Should` per pattern with a count and three examples:

- Comments that restate the code beside them, including ones that only translate the identifier into another language, and documentation comments on code that is not a published library when they say nothing the name does not
- Commented-out code
- Section markers and banners (`// ---- init ----`, `#region` used to hide length)
- Change narration, history, author or date stamps, and decision stamps (review codes, ticket numbers, which person or tool decided): that belongs in version control or a decision record
- Comments that contradict the code

Move, naming the target file: long background, module overviews, usage walkthroughs, and notes or instructions written for AI assistants go to `docs/` or the project's `CLAUDE.md`. Report when such blocks sit inline.

Keep: why this approach over the obvious one; a non-obvious constraint or workaround with its source; the origin of an algorithm or formula; preconditions and side effects a caller must know; API documentation on a published library; license headers; tool directives.

Comment blocks longer than three lines are the places to look.

## Project conventions

Find them by following what `CLAUDE.md` and `AGENTS.md` point to (`docs/`, `.ai/`, ADR and decision folders), then:

- A candidate that contradicts a written convention is dropped. A `Must` still stands
- Code that breaks the project's own written rule is a `Should` citing the rule, even where the rule is stricter than the defaults here
- A candidate covered by a recorded decision or a documented known limitation goes under Accepted, citing the document. A `Must` stays a `Must`: cite the document and say whether the premise it states still holds
- Where the project rules that existing code is not changed retroactively, pre-existing occurrences go under Accepted with a count

## Not findings

- Anything a formatter, linter, or analyzer enforces: name the rule once under Outside this review, do not list occurrences
- Naming and style taste that is consistent within the project
- Procedural service code and data-only models in a CRUD API; missing domain-driven or object-oriented patterns
- Framework boilerplate: startup, dependency registration, entity configuration, routing tables
- Missing tests, and performance tuning with no trigger
- Security weaknesses, and correctness bugs that are not about concurrency, memory, transactions, or resource lifetime: one line under Outside this review, not analyzed here
- A problem that can only be confirmed by running the code: put it under Coverage as not checked

## Diff mode

- Judge the changed lines, reading callers and callees as far as needed to judge them
- A pre-existing problem is a finding only when the change makes it worse: it adds the third copy or a second large one, changes one copy of a duplicated rule and not the others, pushes a unit over a threshold, or adds a caller to an unsafe path. Cite the pre-existing locations too
- Search the whole repository for copies of newly added logic before calling it new
- A new abstraction is judged by the scale table at the project's tier
- A second way of doing something the project already does one way is a `Should`
