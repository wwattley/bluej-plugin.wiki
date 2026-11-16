# Testing and Evaluation

## Strategy

- **Unit tests** (JUnit 5) for the event factory, model classes and each summary calculation.
- **Exporter tests** that write a real JSON/PDF file, check it, and delete it afterwards.
- **Manual tests** inside BlueJ 6 for listeners, menu item and output files, since the `plugin` package needs a running BlueJ.

Run all automated tests:

```bash
mvn test
```

## Automated test inventory (38 tests in 8 classes)

| Test class | Tests | What is verified |
|------------|-------|------------------|
| `EventFactoryTest` | 6 | Sequence increments within a factory and is independent between factories; package and class events carry names; compile success and compile error events carry their details |
| `SessionTest` | 5 | Empty session has null timestamps; start time set only by `SESSION_START`; end time only by `SESSION_END`; event list is read-only; order preserved |
| `CompilationSummaryTest` | 6 | Empty session gives zeros; 1 success = 100%; 1 failure = 0%; 2 success + 1 fail = 66.7%; error frequency per category code; sample schema numbers reproduced |
| `ActivitySessionTest` | 9 | Empty and session-only cases; 60-second cap on gaps; gaps under 60 s counted fully; trailing activity before session end; last-event-is-activity contributes 0; package open/close are activity; session start/end are not |
| `ClassLifeSummaryTest` | 2 | Empty counts; creation and deletion counted |
| `SessionSummaryTest` | 2 | Exposes its session; all three sub-summaries populated |
| `JsonExporterTest` | 6 | File created; root has `session`, `summary`, `events`; ISO timestamps and duration; summary fields; events carry `seq`, timestamp and short type code; empty session gives null timestamps and zero duration |
| `PdfExporterTest` | 2 | PDF file created; file size above a minimum |

## Results

Record the output of `mvn test` here before submission.

| Run date | Tests run | Failures | Errors | Skipped |
|----------|-----------|----------|--------|---------|
| | | | | |

## Coverage

Add the JaCoCo plugin to the pom, run `mvn test jacoco:report`, and record line coverage:

| Package | Line coverage |
|---------|---------------|
| `events` | |
| `model` | |
| `export` | |
| `plugin` | Not unit-testable without BlueJ; covered by manual tests |

## Manual test cases

| ID | Scenario | Expected | Result |
|----|----------|----------|--------|
| M1 | Install jar and restart BlueJ | Extension listed in Preferences → Extensions | |
| M2 | Open a package | `PO` event in JSON | |
| M3 | Compile valid code | `CS` event; success rate updated | |
| M4 | Compile code with a type error | `CE` event with category `TYP`; appears in error chart | |
| M5 | Delete a class | `CD` event; `classes_deleted` = 1 | |
| M6 | Tools → End Session | `.json` and `.pdf` written | |

## Evaluation against goals

| Goal | Met? | Notes |
|------|------|-------|
| Session start/end recorded | Yes | |
| Package, compile and class-deletion events | Yes | Wired to BlueJ listeners |
| Class-created events | Partial | Tracker and factory support it; no listener calls it yet |
| Program execution events | No | Not implemented |
| Compilation summary and error categories | Yes | Tested |
| Active/idle time | Yes in JSON | Computed and tested; PDF section is a placeholder |
| JSON export | Yes | Tested |
| PDF export | Partial | Header and error chart; timeline and active/idle chart stubbed |
| Real student/session IDs | No | Placeholders |

## Demo

Demo video: **[add link]**. Check that it opens without signing in.
