# Setup and Run

## Prerequisites

| Requirement | Version | Check |
|-------------|---------|-------|
| JDK | 21 | `java -version` |
| Maven | 3.8+ | `mvn -version` |
| BlueJ | 6.x | Help → About BlueJ |
| Git | any | `git --version` |

Windows 11 and Linux (Arch) are used by the team; commands are identical apart from path separators.

## 1. Get the code

```bash
git clone https://github.com/wwattley/bluej-plugin.git
cd bluej-plugin
git checkout develop
```

The BlueJ extension API is included as `lib/bluej.jar`. Gson, OpenPDF, JFreeChart and JavaFX are downloaded by Maven.

## 2. Build and test

```bash
mvn clean package
```

This compiles the code, runs the JUnit tests and produces a shaded jar with all dependencies:

```
target/bluej-extension-1.0-SNAPSHOT.jar
```

To skip tests: `mvn clean package -DskipTests`.

## 3. Install into BlueJ

Copy the jar into BlueJ's `extensions` folder and restart BlueJ.

| OS | Typical extensions folder |
|----|---------------------------|
| Windows | `C:\Program Files\BlueJ\lib\extensions\` |
| Linux | `<BlueJ install dir>/lib/extensions/` |
| macOS | `BlueJ.app/Contents/Resources/Java/extensions/` |

> Confirm the folder for your install. Loaded extensions are listed under **Preferences → Extensions**.

## 4. Use

1. Start BlueJ and open a project. A session starts automatically.
2. Work as normal: open and close packages, compile (successfully and with errors), delete classes.
3. Choose **Tools → End Session**.
4. Two files appear in BlueJ's working directory: `SESSION_ID_PLACEHOLDER.json` and `SESSION_ID_PLACEHOLDER.pdf`. The console prints `[JsonExporter] Session exported to ...` and `[PdfExporter] Session exported to ...`.

Identifiers are placeholders in this version, so a new export overwrites the previous one. Rename or move the files after each session.

### Example JSON structure

```json
{
  "session": {
    "session_id": "SESSION_ID_PLACEHOLDER",
    "student_id": "STU_ID_PLACEHOLDER",
    "start_time": "2026-11-16T14:00:00Z",
    "end_time": "2026-11-16T14:20:00Z",
    "duration_seconds": 1200
  },
  "summary": {
    "total_compilations": 3,
    "successful_compilations": 2,
    "failed_compilations": 1,
    "compile_success_rate": 66.67,
    "active_seconds": 95,
    "idle_seconds": 1105,
    "classes_created": 0,
    "classes_deleted": 0,
    "error_frequency": { "TYP": 1 }
  },
  "events": [
    { "seq": 1, "timestamp": "2026-11-16T14:00:00Z", "type": "SS", "details": {} }
  ]
}
```

> Illustrative values. Replace with the output of a real run for the final submission.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `release version 21 not supported` | Maven using an older JDK | Set `JAVA_HOME` to JDK 21 |
| Extension not listed in BlueJ | Jar in wrong folder or BlueJ not restarted | Re-copy the jar and restart |
| No files after End Session | Extension failed to load or write error | Check the BlueJ debug log for `[JsonExporter]` / `[PdfExporter]` errors |
| PDF has "not available" text for active/idle and an empty timeline | Those sections are not implemented yet | Expected in this version; the JSON contains the values |

## Generating JavaDoc

```bash
mvn javadoc:javadoc
```

Open `target/site/apidocs/index.html`.
