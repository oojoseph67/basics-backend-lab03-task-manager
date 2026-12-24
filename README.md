# Laboratory Work 3 — In-Memory Task Manager

Console task manager practising data classes, sealed classes, interfaces and collections.

## Contents
- `src/main/kotlin/Models.kt` — `Task`, `Priority`, sealed `TaskResult`
- `src/main/kotlin/TaskRepository.kt` — in-memory CRUD, search, filtering, statistics
- `src/main/kotlin/TaskService.kt` — validation and service layer
- `src/main/kotlin/Main.kt` — interactive console menu
- `screenshots/` — running application captures
- `notes.txt` — submission notes and checklist

## Run
```bash
./gradlew -q run --console=plain
```
Menu options: list, create, toggle completion, delete, search, statistics, exit.
