# Mission Control

**Resume AI-assisted work with the evidence, decisions and next step still attached.**

A useful conversation can produce a finding, a draft and a decision—then leave you to reconstruct how they fit together when you return. Mission Control’s fictional walkthrough shows a different way to resume: see what changed, what still needs checking, what needs your judgment, and what to do next.

Follow one article from a paused draft through research, an owner decision, a revision and later publication results. For developers, the repository also includes a **working Python/SQLite importer** for turning your own normalized JSON or CSV exports into queryable local snapshots.

[Try the walkthrough](#try-the-walkthrough-in-three-minutes) · [Use the importer](#start-with-the-importer) · [Read the architecture](docs/ARCHITECTURE.md)

## Read the story behind Mission Control

[**The Architecture Behind My AI Assisted Work — Substack**](https://thesovereignai.substack.com/p/the-architecture-behind-my-ai-assisted) explains the broader workflow and the reasons for separating source records, manuscripts, reporting and access. The [**Field Notes edition on LinkedIn**](https://www.linkedin.com/pulse/architecture-behind-my-ai-assisted-work-vladimir-stojanovski-bnvif) is another way to read the accompanying article.

The articles describe the broader personal setup. This repository is its smaller public demonstration and reusable importer; the code’s implemented scope is described below.

## What makes the workflow useful?

- **Return with context.** Keep the article, open question, draft version and next action together, rather than starting again from a blank chat.
- **See the limits of the evidence.** A review can finish with a source gap. The missing source and its older observation date stay visible.
- **Keep judgment with the owner.** A finding can suggest a change; the walkthrough separates that proposal from the owner’s decision and the revised draft.
- **Turn results into the next question.** Keep measurements tied to their destination, definition and date, then carry a useful reader question into the same review.

### A completed review can still need your decision

[![Synthetic Mission Control review: three of four sources read, one unavailable source with an older date, and an article finding awaiting owner review](docs/images/review-evidence.jpg)](docs/images/review-evidence.jpg)

*Actual demo UI, entirely synthetic data. The review has finished; the draft is still v3 and the owner’s review is pending. “Completed” does not imply that every source was available or that the draft has changed.*

## Try the walkthrough in three minutes

**Python 3.11+ · standard library only · no account or package installation.** SQLite JSON support is required and normally bundled with Python.

```sh
git clone https://github.com/vladprosper/mission-control-demo.git
cd mission-control-demo
python3 scripts/review.py
```

Open the printed loopback URL on the same computer. Six clicks take you through:

**Paused draft → scheduled review → new evidence → your decision → revised draft → publication results → next question.**

Use **How it works** to inspect the reference architecture. The article’s manuscript, research record and conversation buttons open local mock targets. Keep the terminal open; Ctrl+C stops the demo. On Windows use `py -3` in place of `python3`.

**What runs:** Python serves the interface and SQLite validates the story transitions. **What is simulated:** research, agent actions, Notion, manuscript edits, scheduled reviews and publication. No AI model, external service or publishing account is called. Story and technical-workbench state are separate in-memory stores; restarting the server discards their changes.

[Walkthrough GIF](https://github.com/vladprosper/vladprosper/blob/main/mission-control-walkthrough.gif) · [Presenter script](docs/DEMO_GUIDE.md) · [Mock article actions](docs/ARTICLE_ACTIONS.md)

### Results should help you decide what to investigate next

[![Synthetic publication-results view: separate Substack views and LinkedIn impressions, collection dates, unknown subscriber impact and a reader question for the next review](docs/images/results-next-question.jpg)](docs/images/results-next-question.jpg)

*Actual demo UI, entirely synthetic data. Views and impressions retain separate meanings and dates. Subscriber impact remains unknown; the reader’s question supplies a concrete next research direction.*

## What you can reuse today

The importer is usable independently of the fictional story. For example, normalize a daily export from an editorial tracker or reporting tool to the documented contract, import it, and query the latest records without double-counting a replay or treating a new import as fresh evidence. You supply the files; the importer does not collect them from those services.

| Your goal | Start here |
| --- | --- |
| Explore the workflow and explain it to someone | Run the walkthrough above; use the [presenter script](docs/DEMO_GUIDE.md) |
| Import your own normalized exports | Use the CLI below or the [Python API](docs/IMPORTER.md) |
| Understand why a batch was accepted or rejected | Open `/technical/` on the demo server for the [preview workbench](docs/WORKBENCH.md) |
| Adapt the design | Read the [architecture](docs/ARCHITECTURE.md), [data contract](docs/DATA_CONTRACT.md) and [limits](docs/LIMITATIONS.md) |

## Start with the importer

```sh
git clone https://github.com/vladprosper/mission-control-demo.git
cd mission-control-demo
python3 -m mission_control --as-of 2026-10-19T12:00:00Z validate examples/importer/records.json
python3 -m mission_control --db output/tutorial.sqlite3 --as-of 2026-10-19T12:00:00Z import examples/importer/records.json
python3 -m mission_control --db output/tutorial.sqlite3 --as-of 2026-10-19T12:00:00Z import examples/importer/records.csv
python3 -m mission_control --db output/tutorial.sqlite3 --as-of 2026-10-19T12:00:00Z import examples/importer/newer.json
python3 -m mission_control --db output/tutorial.sqlite3 --as-of 2026-10-19T12:00:00Z report
python3 -m mission_control --db output/tutorial.sqlite3 --as-of 2026-10-19T12:00:00Z export > output/export.json
```

Use a new database path for a clean run. Expected results: validation reports 2 unique records without accessing a database; JSON inserts 2; CSV skips 2 duplicates; the newer snapshot updates 1. The report contains 1 scheduled and 1 verified record, 1 stale observation and 1 missing metric. The other metric is an observed **zero clicks**, not missing. Every example record and evidence reference is invented.

To see whole-batch rejection, run:

```sh
python3 -m mission_control --db output/tutorial.sqlite3 --as-of 2026-10-19T12:00:00Z import examples/importer/invalid.json
```

It exits **2**, reports the invalid second row on stderr, and leaves records and import summaries unchanged. Successful commands emit JSON on stdout and exit 0. Omit `--as-of` for current UTC time when working with your own exports. On Windows use `py -3` in place of `python3`.

## Use it from Python

Run from the checkout root, or add the checkout to your Python import path:

```python
from contextlib import closing
from mission_control import connect, initialize, load_file, import_records, report, timestamp

as_of = timestamp("2026-10-19T12:00:00Z")
with closing(connect("output/api-example.sqlite3")) as db:
    initialize(db)
    counts = import_records(db, load_file("examples/importer/records.json"), as_of)
    result = report(db, as_of, freshness_days=14)
    print(counts)
    print(result["quality"])
    for row in db.execute("SELECT source, external_id, status, metric_value FROM record_details"):
        print(dict(row))
```

There is no package installation or hosted service involved. [API and CLI reference](docs/IMPORTER.md) · [Input contract](docs/DATA_CONTRACT.md) · [SQL schema and version policy](docs/SCHEMA.md).

## What the code guarantees

| Behavior | Implementation |
| --- | --- |
| Validate the entire file before writes | Required fields, five statuses, dates, finite metrics, duplicate identities and HTTPS reference format |
| Commit a batch atomically | Records and successful import summary share one SQLite transaction; late conflicts roll back earlier writes |
| Replay without replacing unchanged records | Canonical SHA-256 content comparison under `(source, external_id)`; original `imported_at` retained |
| Accept corrections only when newer | Changed content requires a strictly newer `source_updated_at` |
| Keep missing values and provenance | `null` stays unknown; zero stays zero; observation, source update and import timestamps remain distinct |
| Query without parsing JSON yourself | `record_details` SQL view over current normalized records |
| Refuse unknown database versions | Version and expected column checks; no automatic in-place migration |

Idempotency applies to **record state**, not the entire database: a successful duplicate-only import still adds an import summary. The store keeps latest snapshots, not a complete version history. It never fetches or verifies an evidence URL. A `verified` status means the required fields are consistent, not that an external result was independently checked.

## Input and schema

Your input is a JSON array of records or a CSV with matching field names. A minimal record:

```json
{
  "source": "editorial_tracker",
  "external_id": "ART-101",
  "title": "Synthetic guide to procurement approvals",
  "workstream": "Research",
  "status": "drafted",
  "source_updated_at": "2026-10-19T09:00:00Z"
}
```

Source names are namespaces you choose, not a fixed list of mock connectors. Optional fields include observation dates, intended/submitted/verified timestamps, an HTTPS evidence reference, and a nonnegative numeric metric with its unit. The [contract](docs/DATA_CONTRACT.md) specifies all fields and constraints.

```mermaid
flowchart LR
    Input[Your normalized JSON or CSV] --> Validate[Whole-batch validation]
    Validate --> Identity[Identity and update precedence]
    Identity --> Transaction[Atomic SQLite transaction]
    Transaction --> Records[(Current records and import summaries)]
    Records --> SQL[SQL view or JSON report/export]
```

The [schema.sql](mission_control/schema.sql) file is applied by `initialize()`. [SCHEMA.md](docs/SCHEMA.md) explains keys, JSON storage, the SQL view and upgrading from the original unversioned demo.

## Inspect an import before applying it

The technical workbench previews an import on a temporary SQLite copy, shows the transaction trace and field changes, then requires an accepted preview before applying to its disposable sandbox. For example, a newer draft changes `planned` to `drafted`; a conflicting older snapshot rejects the entire transaction.

[![Fictional workbench preview showing transaction steps and field changes before Apply](docs/images/workbench-preview.jpg)](docs/WORKBENCH.md)

*Existing technical-lab screenshot; all data is fictional. [Read the preview-to-apply explanation and open the full-size image](docs/WORKBENCH.md). The source database is unchanged.*

## Tests and documentation

```sh
python3 -m unittest discover -s tests -v
python3 scripts/smoke_test.py
```

Hosted checks cover Python 3.11–3.14 on Ubuntu, macOS and Windows; see [CI results](https://github.com/vladprosper/mission-control-demo/actions/workflows/ci.yml). **65 tests pass**, plus the CLI/HTTP smoke checks. Tests cover actual transactions and injected failures, duplicate replay, update conflicts, SQL queries, unknown schema refusal, non-mock inputs, export/reimport, a fresh database CLI workflow and the separate story. The smoke script uses temporary files and OS-assigned loopback ports.

- [Importer guide](docs/IMPORTER.md): commands, Python calls, errors and worked example.
- [Data contract](docs/DATA_CONTRACT.md): normalization, validation and provenance.
- [Schema guide](docs/SCHEMA.md): tables, SQL queries and version policy.
- [Developer guide](docs/DEVELOPMENT.md): module map and demo HTTP interface.
- [Test evidence](docs/TEST_RESULTS.md) and [limitations](docs/LIMITATIONS.md).

## Boundaries and reuse

This is a small local utility with a narrow snapshot contract, not a general ETL framework or production agent platform. There are no live integrations, credential handling, authentication, managed backups, background jobs, historical queries or production deployment hardening. Use a dedicated database, follow your data-handling requirements and do not expose the demo server to a network.

Vladimir Stojanovski · [The Sovereign AI Enterprise on Substack](https://thesovereignai.substack.com) · [Field Notes newsletter on LinkedIn](https://www.linkedin.com/newsletters/the-sovereign-ai-enterprise-7467038627295043584) · [LinkedIn profile](https://www.linkedin.com/in/vlads/).

Prepared with AI assistance and executable checks. Published files and examples contain no operational data. The code and associated documentation are available under the [MIT License](LICENSE), copyright 2026 Vladimir Stojanovski. See [NOTICE.md](NOTICE.md) for the scope of this publication and separately linked presentation materials.
