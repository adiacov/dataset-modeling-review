# Dataset Modeling Review Brief

## Project name

`dataset-modeling-review`

## CLI command

`dataset-review`

## Tagline

Turn dataset profiling facts into modeling questions, assumptions, and validation checks.

## Origin

This project came from the user's experience after ingesting data in a data engineering capstone project.

The hard part was not only profiling the data. The hard part was deciding what to do next:

- how to reason about nulls;
- how to handle categorical columns;
- what modeling choices to consider;
- what assumptions should be documented;
- what validation checks should be added.

Existing profiling tools can show facts about the data, but they do not necessarily help translate those facts into modeling questions, assumptions, and validation checks.

## Problem statement

When working with a new or unfamiliar dataset, there is often a gap between initial data profiling and practical modeling decisions.

A data professional may know column types, null counts, distinct values, and basic distributions, but still be unsure what questions to ask, what assumptions to validate, and what checks should exist before trusting downstream models or analysis.

## Target user

Data professionals working with new or unfamiliar datasets who need help moving from raw profiling facts to modeling decisions, documented assumptions, and candidate validation checks.

This includes roles such as data engineers, analytics engineers, analysts, and data scientists.

## Terminology

In this project, "data professionals" refers to people working hands-on with data, including data engineers, analytics engineers, analysts, and data scientists.

Use "data professionals" as the umbrella term across project documentation after this clarification.

## Usage scenario

A data professional receives or ingests a new dataset.

They can already run profiling tools to see basic facts such as column names, inferred types, null counts, distinct values, min/max values, and samples.

The remaining question is what those facts imply for modeling and validation.

The data professional runs the tool against the dataset. The tool generates a review report with:

- possible modeling questions;
- candidate assumptions to confirm;
- fields that may require closer inspection;
- candidate validation checks;
- notes about uncertainty where domain knowledge is required.

The report is used as a thinking aid before creating downstream models, documentation, or validation rules.

## Core idea

A local tool that inspects a dataset and generates a modeling review report.

The report should not claim to know the correct business rules. Instead, it should help the user ask better questions, identify assumptions, and decide what should be validated.

## Lifecycle position

The tool is intended for the stage after data has been ingested or received, when a data professional has access to a raw or staging dataset and needs to decide how to model, document, and validate it.

It sits between basic profiling and implementation of downstream models or validation rules.

The tool does not replace profiling tools. It uses profiling-style observations as input to generate modeling questions, candidate assumptions, and candidate validation checks.

## MVP boundary

The first version should support a local tabular dataset, with CSV as the first input format.

The first output format should be Markdown because the primary artifact is a human-readable modeling review report.

Future versions may add additional input sources and structured output formats.

Example command:

```bash
dataset-review data/orders.csv --out review.md
```

## Expected report sections

The MVP report should include:

### Dataset overview

Basic facts about the input dataset:

- row count;
- column count;
- column names;
- inferred column types.

### Field review

Per-column observations that may matter for modeling:

- null presence;
- uniqueness;
- low-cardinality categorical candidates;
- numeric ranges;
- timestamp-like fields;
- suspicious values or patterns.

### Modeling questions

Questions the user should answer before modeling:

- What does one row represent?
- Which fields identify an entity or event?
- Are nulls expected, invalid, or meaningful?
- Are zero or negative numeric values valid?
- Are categorical values stable and documented?

### Candidate assumptions

Possible assumptions that may need confirmation:

- this field should be unique;
- this field should not be null;
- this field has a known set of values;
- this numeric field should be within an expected range;
- this timestamp field should follow ordering constraints.

### Candidate validation checks

Candidate checks to consider if assumptions are confirmed:

- not null;
- uniqueness;
- accepted values;
- numeric range;
- timestamp ordering;
- row count or freshness checks, if relevant.

### Uncertainty notes

Places where the tool cannot know the answer and domain knowledge is required.

The intended reasoning flow is:

```text
observation -> question -> assumption -> validation check
```

## MVP heuristics

The MVP should use simple, explainable heuristics.

Each heuristic should produce:

- an observation;
- a modeling question;
- a candidate assumption;
- candidate validation checks, when appropriate.

The key design principle is:

```text
heuristics should suggest, not decide
```

### Identifier candidate

If a column is unique or nearly unique and has few or no nulls, flag it as a possible identifier.

Question:

- Does this field identify one entity or event?

Candidate assumptions:

- this field should be present;
- this field should be unique.

Candidate validation checks:

- not null;
- uniqueness.

### Null-heavy field

If a column has many nulls, flag it for interpretation.

Question:

- Are nulls expected, invalid, unknown, not applicable, or meaningful?

Candidate assumptions:

- nulls are allowed because they represent a known state;
- or nulls are invalid and should be investigated.

Candidate validation checks:

- not null, only if nulls are invalid;
- conditional checks, if nulls are valid only under certain conditions.

### Low-cardinality field

If a text/category-like column has a small number of distinct values, flag it as a possible categorical field.

Question:

- Are these values documented and stable?

Candidate assumptions:

- the field has a known set of accepted values.

Candidate validation checks:

- accepted values.

### Numeric outliers or suspicious ranges

If numeric fields contain negative values, zero values, or extreme ranges, flag them for review.

Question:

- Are these values valid business cases, corrections, or data quality issues?

Candidate assumptions:

- values should be within an expected range.

Candidate validation checks:

- min/max range checks, if expectations are confirmed.

### Timestamp-like fields

If fields look like dates/timestamps, flag them for temporal reasoning.

Questions:

- Are these timestamps required?
- Are there ordering relationships between timestamp fields?

Candidate assumptions:

- important timestamps should not be null;
- start time should be before end time.

Candidate validation checks:

- not null;
- timestamp ordering.

## MVP success criteria

The MVP is successful if it can take one local tabular dataset and generate a Markdown report that helps a data professional answer:

- What does this dataset appear to contain?
- What should I inspect before modeling it?
- What assumptions might need confirmation?
- What validation checks might be useful after assumptions are confirmed?

The report does not need to be complete or always correct. It should be useful enough to guide a first review of an unfamiliar dataset.

A successful MVP should:

- run locally from a CLI command;
- support at least one realistic CSV dataset;
- generate a readable Markdown report;
- include dataset overview, field review, modeling questions, candidate assumptions, and candidate validation checks;
- clearly mark uncertainty instead of presenting guesses as facts;
- avoid requiring external services or stack-specific setup.

## Open questions

- What should the project be called?
- Should the first implementation use Python with pandas, Python with DuckDB, or another local engine?
- What realistic sample dataset should be used for the first demo?
- How opinionated should the report be versus mostly question-driven?
- Should the tool produce only a report, or also a machine-readable intermediate representation later?
- What thresholds should define "nearly unique," "low cardinality," "null-heavy," or "suspicious range"?
- Should configuration be added in the MVP, or should thresholds be hardcoded first?
- How should the report distinguish observations from assumptions and recommendations?

Current implementation preference: start with pandas unless there is a strong reason that DuckDB is a must-have technology for the MVP. DuckDB can be added later as an optional engine or plugin if needed.

## First implementation task

Create a CLI that accepts a local CSV file and writes a Markdown report.

Initial command shape:

```bash
dataset-review data/orders.csv --out review.md
```

The first implementation should:

1. read the CSV file;
2. compute basic dataset and column profile facts;
3. apply the MVP heuristics;
4. generate a Markdown report with the expected sections;
5. include at least one sample CSV and expected or example report;
6. include minimal tests for profiling and report generation.

Do not add external services, databases, web UI, or stack-specific integrations in the first implementation.

## Non-goals for MVP

- no automatic data cleaning;
- no automatic data modeling;
- no production pipeline integration;
- no web application;
- no tool-specific configuration generation;
- no claim that business rules can be inferred with certainty.

## Handoff summary

Build `dataset-modeling-review` as a small local CLI with the command `dataset-review`.

Start with a local tabular dataset, with CSV as the first input format. Generate a Markdown report as the first output format. Use pandas unless there is a strong reason not to.

The first implementation should focus on computing basic profiling facts, applying simple explainable heuristics, and producing a readable modeling review report.

Do not add external services, web UI, database integrations, production pipeline integration, or tool-specific configuration generation in the MVP.
