# Introduction

## Project purpose

Instructors have little visibility into how students actually work in an IDE. This plugin runs inside BlueJ, records what happens during a programming session, and turns it into structured data (JSON) and a readable report (PDF) so that coding activity, compilation behaviour and common mistakes can be analysed.

## Team and roles

| Member | Role | Responsibilities | Main packages |
|--------|------|------------------|---------------|
| [Name], Dev A | Events and plugin integration | Event model, event types, event factory, error categorisation, BlueJ listeners and menu | `events`, `plugin` |
| [Name], Dev B | Sessions and summaries | Session model, session tracking, summary computation | `model` |
| [Name], Dev C | Exporters | JSON exporter, PDF exporter (Strategy-based) | `export` |

> Replace bracketed names and add a one-line summary of each member's contributions (features, tests, docs) before submission.

## Scope

### Implemented
- Runs as a BlueJ 6 extension (Java 21, `bluej.extensions2` API, JavaFX menu item).
- A session starts when the extension loads and ends when the user selects **Tools → End Session**.
- Seven event types, each with a short code: session start/end (`SS`, `SE`), package open/close (`PO`, `PC`), class created/deleted (`CC`, `CD`), compile succeeded/error (`CS`, `CE`).
- BlueJ listeners wired for package open/close, class removal and compilation results.
- Compile errors are classified into categories (symbol, type, syntax, braces, missing return, other).
- Session summary: compilation totals, success rate and per-category error counts; active vs idle seconds; classes created and deleted.
- JSON export (`session`, `summary`, `events` blocks) and PDF export (header table and error-frequency bar chart).
- Automated JUnit 5 tests for events, model, summaries and both exporters.

### Partially implemented / planned
- Class-created events: the factory and tracker methods exist, but no BlueJ listener calls them yet.
- Program execution events (runs, runtime exceptions) are not recorded.
- PDF report: the active/idle chart and the progression timeline sections are stubbed out and currently print placeholder text.
- Student and session identifiers are placeholders (`STU_ID_PLACEHOLDER`, `SESSION_ID_PLACEHOLDER`), so each export overwrites the previous one.

### Out of scope
- Uploading telemetry to a server, real-time dashboards, and IDEs other than BlueJ.

## Technology summary

| Item | Choice |
|------|--------|
| Language / build | Java 21, Maven |
| IDE host | BlueJ 6 (extension API jar in `lib/bluej.jar`) |
| UI | JavaFX 21.0.2 (`MenuItem`) |
| JSON | Gson 2.15.0 |
| PDF and charts | OpenPDF 1.3.40, JFreeChart 1.5.6 |
| Testing | JUnit 5.11.4 |
| Packaging | maven-shade-plugin (single extension jar with dependencies) |

## Repository workflow

Work is done on feature branches (`SessionModelExt`, `NewExporterStrategy`) merged into `develop`; `main` holds the initial skeleton.
