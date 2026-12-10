# WarGuyAI | Technical portfolio

A guide for engineers, technology leaders and prospective collaborators who want to understand my work beyond the profile summary.

I work across AI adoption, enterprise process modernization, organizational leadership and practical software integration. My development approach is requirements-led and AI-assisted: define the problem, establish constraints, design the workflow, iterate on the implementation and test the result.

## Start with reproducible public work

| Project | Evidence | Scope |
|---|---|---|
| [Financial Audit & AI Data Pipeline](https://github.com/WarGuyAI/financial-audit-data-pipeline) | [Source](https://github.com/WarGuyAI/financial-audit-data-pipeline/tree/main/src/fadp), [tests](https://github.com/WarGuyAI/financial-audit-data-pipeline/tree/main/tests), [CI](https://github.com/WarGuyAI/financial-audit-data-pipeline/actions) | PySpark/Delta Lake medallion pipeline on synthetic financial data; runs locally, not yet verified on Databricks |
| [Shah OS Framework](https://github.com/WarGuyAI/shah-os-framework) | [Source code](https://github.com/WarGuyAI/shah-os-framework/tree/main/shah_os_framework), [tests](https://github.com/WarGuyAI/shah-os-framework/tree/main/tests), [successful CI run](https://github.com/WarGuyAI/shah-os-framework/actions/runs/47465490505) | Offline Python demonstration of controlled agent workflows |
| [Rise to Peace Nonprofit Tools](https://github.com/WarGuyAI/rise-to-peace-nonprofit-tools) | [Source code](https://github.com/WarGuyAI/rise-to-peace-nonprofit-tools/tree/main/nonprofit_tools), [tests](https://github.com/WarGuyAI/rise-to-peace-nonprofit-tools/tree/main/tests), [successful CI run](https://github.com/WarGuyAI/rise-to-peace-nonprofit-tools/actions/runs/47464795360) | Offline CSV validation and duplicate review with synthetic data |
| [Active Intelligence](https://www.risetopeace.org/live/) | Public research interface | Live source-linked research platform; not an open-source release |
| [Hugging Face](https://huggingface.co/WarGuyAI) | Companion portfolio | See profile for any published models, datasets or Spaces |

The linked CI runs completed successfully on Python 3.10 and 3.12. They establish that the public demonstration test suites ran, not that a private system has been independently audited or certified.

## Case study 0 — Financial data pipeline (flagship)

**Problem:** Financial records from several sources arrive with duplicates, missing keys, bad amounts and orphaned references, and reports built on them cannot be trusted.

**Design:** Bronze keeps raw data with batch lineage; silver types, validates, deduplicates and MERGEs, sending every rejected row to quarantine with a reason code; gold builds Spark SQL tables for budget variance, aging, reconciliation exceptions and duplicate-payment indicators. A quality gate rejects bad batches, reruns are idempotent, and the data generator plants known defects so tests can check the pipeline finds exactly those.

**Try it:** see the [README](https://github.com/WarGuyAI/financial-audit-data-pipeline#run-it-locally).

**Trade-offs:** About 1,100 synthetic rows; no scale or performance claims. Indicators are review prompts, not findings. Databricks execution, Unity Catalog permissions and the Oracle extraction pattern are written but unverified.

## Case study 1 — Controlled agent workflows

**Problem:** Agents working across separate applications can lose task ownership, repeat work or take actions outside their intended scope.

**Design:** Define role-specific tool permissions, explicit ownership and handoffs, sensitive-action approval gates, spending limits and an auditable record of decisions.

The public Shah OS example implements a simplified, in-memory version of the pattern:

```mermaid
flowchart TD
    A[Task with owner and category] --> B[Check ownership and role permission]
    B -->|Denied| X[Stop]
    B -->|Allowed| C{Sensitive category?}
    C -->|Yes| D[Wait for human approval]
    D --> E[Check configured cost cap]
    C -->|No| E
    E -->|Within cap| F[Execute mock tool]
    E -->|Over cap| X
    F --> G[Record tool call]
    F --> H[Handoff or complete]
```

**Try it locally** (requires Python; no credentials or external services):

```bash
git clone https://github.com/WarGuyAI/shah-os-framework.git
cd shah-os-framework
python3 examples/demo.py
python3 -m unittest discover -s tests
```

**Trade-offs:** The example uses trusted in-process callers and mock tools, with no authenticated identity boundary, persistent state or live LLM connection. Its hash chain can detect some changes to retained entries but does not provide externally anchored, immutable storage. The example is educational and should not be used as production authorization or financial controls.

## Case study 2 — Data quality for nonprofit operations

**Problem:** Volunteer and fellowship records can contain incomplete fields, inconsistent names and duplicate contact entries.

**Design:** Normalize common fields, validate required data, identify potential duplicates and explain the reason for each match. Leave merging and selection decisions to people.

```mermaid
flowchart LR
    A[Fictional CSV] --> B[Validate required fields]
    A --> C[Normalize comparison keys]
    C --> D[Find possible duplicates]
    B --> E[Review report]
    D --> E
    E --> F[Human review]
```

**Try it locally:**

```bash
git clone https://github.com/WarGuyAI/rise-to-peace-nonprofit-tools.git
cd rise-to-peace-nonprofit-tools
python3 -m nonprofit_tools.cli check examples/people_sample.csv
python3 -m unittest discover -s tests
```

The sample deliberately contains invalid records, so the CLI returns a nonzero status. No data is merged, deleted, uploaded or sent by this example.

**Trade-offs:** Exact normalized name matching can miss variations and can produce false positives. Phone normalization assumes U.S. formats. Similarity results are review signals, not identity verification.

## Case study 3 — JARVIS, a private AI assistant

**Problem:** Research and routine digital work require switching among tools, retaining context and tracking tasks.

**Project:** A voice-enabled macOS companion using Next.js, TypeScript, Ollama, authenticated integrations, background workers and a Mission Control interface for monitoring tasks.

The following is a high-level illustration of the design, not a disclosure of the private implementation:

```mermaid
flowchart LR
    A[Voice or task input] --> B[Assistant interface]
    B --> C[Task routing]
    C --> D[Local model or authorized integration]
    D --> E[Background worker]
    E --> F[Mission Control and review]
```

**Scope:** Private development project. This repository does not contain JARVIS source code or a downloadable production build. A sanitized demonstration can be prepared without exposing accounts or credentials.

## Case study 4 — Enterprise technology adoption

**Problem:** Distributed teams often work from different spreadsheets, fragmented reports and inconsistent processes.

**Approach:** Gather stakeholder requirements, map existing workflows, consolidate reporting, demonstrate AI use cases, evaluate acquisition and implementation risks, and support adoption through training and human oversight.

**Skills:** Enterprise AI, requirements discovery, stakeholder management, Excel, SharePoint, dashboards, change management, process design and technology evaluation.

**Scope:** Professional experience described at a general level; client and employer identities, internal records and implementation details are intentionally omitted.

## Case study 5 — AI-enabled research and responsible publishing

[Active Intelligence](https://www.risetopeace.org/live/) is a public research platform developed for Rise to Peace. It contains more than 20,000 source-linked records, as documented in my professional portfolio. Related workflows include data ingestion, classification, geolocation, validation and human-reviewed publishing.

I also work on AI-assisted recruitment, procurement research, client intake and editorial quality controls. These are described as experience rather than open-source releases unless a public artifact is actually available.

## Engineering and governance principles

- Start with requirements and measurable outcomes, not the latest tool.
- Treat external input and model output as untrusted until validated.
- Separate read-only tools from tools that can take consequential actions.
- Require appropriate authorization and human review for sensitive decisions.
- Use synthetic data in public examples.
- Document limitations, reproducible tests and the boundary between a demonstration and a deployed system.

## Contact and links

[GitHub](https://github.com/WarGuyAI) | [Hugging Face](https://huggingface.co/WarGuyAI) | [Professional website](https://www.ahmadshahmohibi.com/) | [Rise to Peace](https://www.risetopeace.org/)
