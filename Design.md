# Design

## 1. Class diagram

```mermaid
classDiagram
    direction LR

    class Extension {
        <<BlueJ API>>
    }
    class Main {
        -SessionTracker tracker
        +startup(BlueJ)
        +isCompatible() boolean
    }
    class MenuBuilder {
        +getToolsMenuItem(BPackage) MenuItem
    }
    class SessionTracker {
        -EventFactory factory
        -List~ExporterInterface~ exporters
        -Session current
        +startSession()
        +endSession()
        +recordPackageOpened(String)
        +recordClassDeleted(String)
        +recordCompileSucceeded(List)
        +recordCompileError(...)
    }
    class Session {
        -String sessionId
        -String studentId
        -List~Event~ events
        -Instant startTime
        -Instant endTime
        +addEvent(Event)
    }
    class SessionSummary {
        +getSession() Session
        +getCompilationSummary()
        +getActivitySummary()
        +getClassLifeSummary()
    }
    class CompilationSummary {
        +compute(Session)$ CompilationSummary
    }
    class ActivitySession {
        +compute(Session)$ ActivitySession
    }
    class ClassLifeSummary {
        +compute(Session)$ ClassLifeSummary
    }
    class EventInterface {
        <<interface>>
        +getSequence() int
        +getTimestamp() Instant
        +getEventType() EventTypeEnum
        +getEventDetails() Map
    }
    class Event
    class EventTypeEnum {
        <<enumeration>>
        SESSION_START
        SESSION_END
        PACKAGE_OPEN
        PACKAGE_CLOSE
        CLASS_CREATED
        CLASS_DELETED
        COMPILE_SUCCEEDED
        COMPILE_ERROR
    }
    class EventFactory {
        -AtomicInteger sequenceGenerator
        +createXxxEvent(...) Event
    }
    class ErrorCategorizer {
        +categorize(String) ErrorCategoryEnum
    }
    class ErrorCategoryEnum {
        <<enumeration>>
    }
    class ExporterInterface {
        <<interface>>
        +export(SessionSummary)
        +getDisplayName() String
    }
    class JsonExporter
    class PdfExporter

    Main --|> Extension
    Main *-- MenuBuilder
    Main --> SessionTracker
    Main ..> ErrorCategorizer
    MenuBuilder --> SessionTracker
    SessionTracker --> EventFactory
    SessionTracker o-- Session
    SessionTracker o-- ExporterInterface
    SessionTracker ..> SessionSummary : creates
    SessionSummary --> Session
    SessionSummary *-- CompilationSummary
    SessionSummary *-- ActivitySession
    SessionSummary *-- ClassLifeSummary
    Session o-- Event
    Event ..|> EventInterface
    Event --> EventTypeEnum
    EventFactory ..> Event : creates
    ErrorCategorizer ..> ErrorCategoryEnum
    JsonExporter ..|> ExporterInterface
    PdfExporter ..|> ExporterInterface
    ExporterInterface ..> SessionSummary
```

Deprecated classes `SessionPrinter` and `SessionReport` are omitted.

## 2. Session flow

```mermaid
sequenceDiagram
    participant BlueJ
    participant Main
    participant Tracker as SessionTracker
    participant Session
    participant Sum as SessionSummary
    participant Exp as JsonExporter / PdfExporter

    BlueJ->>Main: startup()
    Main->>Tracker: startSession()
    Main->>BlueJ: register Package, Class, Compile listeners
    loop user works
        BlueJ->>Main: compileError / compileSucceeded / packageOpened ...
        Main->>Tracker: recordXxx(...)
        Tracker->>Session: addEvent(event from EventFactory)
    end
    BlueJ->>Main: Tools > End Session
    Main->>Tracker: endSession()
    Tracker->>Session: addEvent(SESSION_END)
    Tracker->>Sum: new SessionSummary(session)
    Tracker->>Exp: export(summary) for each exporter
    Exp-->>Tracker: writes .json and .pdf
```

## 3. Design patterns

### Factory: `EventFactory`
- **Where:** `events/EventFactory.java` (`createSessionStartEvent()`, `createCompileErrorEvent(...)`, etc.).
- **What it does:** Centralises event creation, assigns the next sequence number from an `AtomicInteger`, and fixes the detail keys for every event type.
- **Benefits:**
  - Callers never supply sequence numbers, so numbering cannot repeat or skip.
  - A new event type needs one enum constant and one factory method.
  - Detail-key names (`package_name`, `class_name`, `files`, ...) are defined once, which the exporters rely on.

```java
public Event createClassCreatedEvent(String className) {
    return createEvent(EventTypeEnum.CLASS_CREATED, Map.of("class_name", className));
}
```

### Strategy: `ExporterInterface`, `JsonExporter`, `PdfExporter`
- **Where:** `export/` package; used in `SessionTracker.endSession()` and configured in `Main.startup()`.
- **What it does:** Each output format is an interchangeable algorithm behind `export(SessionSummary)`. The tracker holds a list and runs each one.
- **Benefits:**
  - The PDF exporter was added without changing `SessionTracker`.
  - The tracker knows nothing about Gson, OpenPDF or files.
  - Exporters can be tested in isolation, and the other format's failure does not affect the first.

```java
for (ExporterInterface exporter : exporters) {
    exporter.export(summary);
}
```

### Observer: BlueJ listeners in `Main`
- **Where:** `plugin/Main.java`, anonymous `PackageListener`, `ClassListener` and `CompileListener` registered with `bluej.addXxxListener(...)`.
- **What it does:** BlueJ is the subject. The plugin registers observers that translate IDE notifications into tracker calls (`recordCompileError`, `recordPackageOpened`, ...).
- **Benefits:**
  - The plugin reacts to IDE activity without polling or modifying BlueJ.
  - IDE-specific code is isolated in `Main`; `events`, `model` and `export` have no BlueJ dependency and are unit-testable.

### Immutable value object: `Event`
- **Where:** `events/Event.java`. All fields are `final`, details are copied with `Map.copyOf`, and there are no setters.
- **Benefits:** Recorded history cannot change after the fact, so summaries and exports are consistent.

### Summary computation via static factory methods
`CompilationSummary.compute(session)`, `ActivitySession.compute(session)` and `ClassLifeSummary.compute(session)` each derive one summary from the event list. `SessionSummary` composes the three, so exporters receive one object and adding a new statistic does not change the event or session classes.

## 4. SOLID principles

| Principle | How the code follows it | Evidence |
|-----------|------------------------|----------|
| **S**ingle Responsibility | One job per class: `Event` holds data, `EventFactory` builds events, `ErrorCategorizer` classifies messages, `Session` stores events, `SessionTracker` manages lifecycle, each summary computes one statistic, each exporter writes one format | Separate file per concern |
| **O**pen/Closed | New exporters and new summaries are added without editing existing exporters or the tracker | `PdfExporter` added beside `JsonExporter`; `endSession()` unchanged |
| **L**iskov Substitution | Any `ExporterInterface` can replace another; any `EventInterface` can replace `Event` | Tracker only calls `export(...)` |
| **I**nterface Segregation | `ExporterInterface` has two small methods; `EventInterface` is four read-only getters | No unused methods forced on implementers |
| **D**ependency Inversion | `SessionTracker` depends on `ExporterInterface`; concrete exporters are injected from `Main` | `new SessionTracker(List.of(new JsonExporter(), new PdfExporter()))` |

### Known limitations
- `SessionTracker` instantiates `EventFactory` itself and `Main` instantiates `ErrorCategorizer` per error; both could be injected.
- `Main.startup()` mixes setup and listener definitions; the listeners could be separate classes.
- `EventTypeEnum` must be edited for each new event type, a deliberate trade-off for fixed codes and type safety.
- The summary classes are computed with static methods, which makes them simple but not substitutable.
