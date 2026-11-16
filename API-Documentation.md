# API Documentation

All classes are in `project.comp3607`. Generate full JavaDoc with `mvn javadoc:javadoc` (output: `target/site/apidocs/index.html`); see [Setup and Run](Setup-and-Run).

| Package | Purpose |
|---------|---------|
| `events` | Event model, event types, error categories, event creation |
| `model` | Session data, session tracking, summaries |
| `export` | Exporting a session summary (JSON, PDF) |
| `plugin` | BlueJ extension entry point |

---

## `events` package

### `interface EventInterface`
| Method | Returns | Description |
|--------|---------|-------------|
| `getSequence()` | `int` | 1-based position of the event in its session |
| `getTimestamp()` | `Instant` | Time the event was created |
| `getEventType()` | `EventTypeEnum` | Kind of event |
| `getEventDetails()` | `Map<String,Object>` | Type-specific data |

### `class Event implements EventInterface`
Immutable event.

| Field | Type | Description |
|-------|------|-------------|
| `sequence` | `int` | Sequence number |
| `timestamp` | `Instant` | `Instant.now()` at construction |
| `type` | `EventTypeEnum` | Event type |
| `eventDetails` | `Map<String,Object>` | Defensive copy (`Map.copyOf`) |

Constructor: `Event(int sequence, EventTypeEnum type, Map<String,Object> eventDetails)`. Throws `NullPointerException` if the map is null or contains nulls. Accessors implement `EventInterface`.

### `enum EventTypeEnum`
| Constant | Code | Details keys |
|----------|------|--------------|
| `SESSION_START` | `SS` | none |
| `SESSION_END` | `SE` | none |
| `PACKAGE_OPEN` | `PO` | `package_name` |
| `PACKAGE_CLOSE` | `PC` | `package_name` |
| `CLASS_CREATED` | `CC` | `class_name` |
| `CLASS_DELETED` | `CD` | `class_name` |
| `COMPILE_SUCCEEDED` | `CS` | `files` (list of file names) |
| `COMPILE_ERROR` | `CE` | `file`, `line`, `message`, `category` |

`String getCode()` returns the short code.

### `enum ErrorCategoryEnum`
`SYMBOL` (`SYM`), `TYPE` (`TYP`), `SYNTAX` (`SYN`), `BRACES` (`BRC`), `MISSING_RETURN` (`RET`), `OTHER` (`OTH`). `String getCode()` returns the code.

### `class ErrorCategorizer`
| Method | Description |
|--------|-------------|
| `ErrorCategoryEnum categorize(String message)` | Normalises whitespace and case, then maps a javac message to a category by keyword (e.g. "missing return statement" → `MISSING_RETURN`, "incompatible types" → `TYPE`). Null or blank input returns `OTHER` |

Private field: `Pattern WHITESPACE`.

### `class EventFactory`
Creates events and numbers them.

| Member | Description |
|--------|-------------|
| `AtomicInteger sequenceGenerator` (private) | Thread-safe counter from 0 |
| `createEvent(type, details)` (private) | Increments the counter and builds the `Event` |
| `createSessionStartEvent()` / `createSessionEndEvent()` | Session boundary events |
| `createPackageOpenEvent(String packageName)` / `createPackageCloseEvent(String packageName)` | Package events |
| `createClassCreatedEvent(String className)` / `createClassDeletedEvent(String className)` | Class lifecycle events |
| `createCompileSucceededEvent(List<String> files)` | Successful compilation |
| `createCompileErrorEvent(String file, int line, String message, ErrorCategoryEnum category)` | Failed compilation |

---

## `model` package

### `class Session`
| Field | Type | Description |
|-------|------|-------------|
| `sessionId`, `studentId` | `String` | Identifiers (currently placeholders) |
| `events` | `List<Event>` | Ordered events |
| `startTime` | `Instant` | Timestamp of the `SESSION_START` event |
| `endTime` | `Instant` | Timestamp of the `SESSION_END` event |

| Method | Description |
|--------|-------------|
| `addEvent(Event)` | Appends the event; sets `startTime`/`endTime` when the event is a session start/end |
| `getEvents()` | Unmodifiable list |
| `getSessionId()`, `getStudentId()`, `getStartTime()`, `getEndTime()` | Accessors |

### `class SessionTracker`
Owns the current session and triggers export.

| Method | Description |
|--------|-------------|
| `SessionTracker(List<ExporterInterface> exporters)` | Registers exporters |
| `startSession()` | Creates a session and records `SESSION_START` |
| `endSession()` | Records `SESSION_END`, builds a `SessionSummary`, runs every exporter, clears the session. No-op if no session is active |
| `recordPackageOpened(String)` / `recordPackageClosed(String)` | Record package events |
| `recordClassCreated(String)` / `recordClassDeleted(String)` | Record class events |
| `recordCompileSucceeded(List<String>)` | Record a successful compile |
| `recordCompileError(String file, int line, String message, ErrorCategoryEnum category)` | Record a compile error |
| `add(Event)` (private) | Adds to the current session if one is active |

### `class SessionSummary`
Aggregates computed statistics for one session. Constructor `SessionSummary(Session)` computes all three parts.

| Method | Returns |
|--------|---------|
| `getSession()` | `Session` |
| `getCompilationSummary()` | `CompilationSummary` |
| `getActivitySummary()` | `ActivitySession` |
| `getClassLifeSummary()` | `ClassLifeSummary` |

### `class CompilationSummary`
Fields: `totalCompilations`, `successfulCompilations`, `failedCompilations` (`int`), `compilationSuccessRate` (`double`, percentage), `errorFrequency` (`Map<String,Integer>` keyed by category code).

| Method | Description |
|--------|-------------|
| `static CompilationSummary compute(Session)` | Counts `CS`/`CE` events and tallies error categories. Success rate is 0 when there are no compilations |
| Getters | One per field |

### `class ActivitySession`
Fields: `activeSeconds`, `idleSeconds` (`long`).

| Method | Description |
|--------|-------------|
| `static ActivitySession compute(Session)` | For each activity event (package open/close, class created/deleted, compile success/error), adds the gap to the next activity event (or to the last event), capped at 60 s. Idle = total session span minus active |
| `static ActivitySession compute()` | Returns zeros |
| `isActivityEvent(Event)` (private static) | Decides which event types count as activity |
| `getActiveSeconds()`, `getIdleSeconds()` | Accessors |

### `class ClassLifeSummary`
Fields: `classesCreated`, `classesDeleted`. `static compute(Session)` counts `CC`/`CD` events; getters for both.

### Deprecated: `SessionPrinter`, `SessionReport`
Earlier console printer and report DTO; no longer used.

---

## `export` package

### `interface ExporterInterface`
| Method | Description |
|--------|-------------|
| `void export(SessionSummary session)` | Exports the summarised session |
| `String getDisplayName()` | Format name (`"JSON"` or `"PDF"`) |

### `class JsonExporter implements ExporterInterface`
Writes `<sessionId>.json` to the working directory with three blocks:

| Block | Contents |
|-------|----------|
| `session` | `session_id`, `student_id`, `start_time`, `end_time`, `duration_seconds` |
| `summary` | compilation counts and rate, `active_seconds`, `idle_seconds`, `classes_created`, `classes_deleted`, `error_frequency` |
| `events` | array of `seq`, `timestamp`, `type` (short code), `details` |

Private helpers: `buildSession`, `buildSummary`, `buildEvents`, `durationSeconds`. Errors are printed to `System.err`.

### `class PdfExporter implements ExporterInterface`
Writes `<sessionId>.pdf` (A4) using OpenPDF.

| Method | Description |
|--------|-------------|
| `export(SessionSummary)` | Builds header, charts and timeline, closes the document |
| `addHeader` (private) | Title and metadata table (IDs, times, compilation totals) |
| `addErrorFrequencyChart` (private) | JFreeChart bar chart of error categories, embedded as an image |
| `addActiveIdleChart`, `addProgressionTimeline` (private) | Currently placeholders |
| `embedChart`, `row`, `header`, `fmt` (private static) | Layout helpers |

---

## `plugin` package

### `class Main extends bluej.extensions2.Extension`
| Method | Description |
|--------|-------------|
| `startup(BlueJ)` | Creates the tracker with `JsonExporter` and `PdfExporter`, starts a session, registers package, class and compile listeners and the menu generator |
| `isCompatible()` | Always `true` |
| `getVersion()` / `getName()` / `getDescription()` | Extension metadata |

Listeners registered: `PackageListener` (open and closing events), `ClassListener` (`classRemoved` only), `CompileListener` (`compileSucceeded`, `compileError`).

### `private static class MenuBuilder extends MenuGenerator`
`getToolsMenuItem(BPackage)` returns the **End Session** item that calls `SessionTracker.endSession()`.
