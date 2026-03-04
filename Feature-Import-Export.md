

## Feature overview

The app supports exporting the current todo list to a JSON file and
importing todos back from a JSON file.

This feature is implemented as a dedicated web component so transfer
logic stays reusable and separate from planner state orchestration.

## User flow

1.  User clicks **Export**.
    - The app serializes current tasks into a JSON payload.
    - Browser download starts with a date-stamped filename.
2.  User clicks **Import**.
    - Hidden file input opens the file picker.
    - Selected JSON is parsed and normalized.
    - Valid tasks are emitted to the planner and replace current task
      list.

## Export behavior

- Export payload shape:

``` json
{
  "version": 1,
  "exportedAt": "2026-03-04T12:00:00.000Z",
  "tasks": [
    {
      "id": "task-id",
      "title": "Task title",
      "completed": false,
      "createdAt": 1709553600000
    }
  ]
}
```

- Filename format: `task-planner-YYYY-MM-DD.json`
- Export uses browser APIs (`Blob`, `URL.createObjectURL`, temporary
  anchor click)

## Import behavior and normalization

Accepted source formats:

- Array of tasks
- Object envelope with `tasks` field

Normalization rules:

- Invalid records are ignored (non-object records, missing/blank
  `title`)
- `createdAt` is coerced to number; invalid values fall back to current
  timestamp
- Missing/invalid `id` gets generated fallback ID
- `completed` is coerced with boolean conversion
- Result list is sorted by `createdAt` descending (newest first)

Error handling:

- Malformed JSON is caught and logged
- Empty/non-array `tasks` input returns an empty result set
- Import file input resets value after each attempt so re-selecting same
  file still triggers import

## Component and file map

- `lit/src/components/task-transfer.ts`
  - UI controls for Import/Export
  - Dispatches `import-tasks` custom event with normalized tasks
- `lit/src/components/task-transfer-utils.ts`
  - Pure utility functions:
    - `buildExportPayload`
    - `buildExportFilename`
    - `extractImportedTasks`
- `lit/src/task-planner.ts`
  - Consumes `<task-transfer>`
  - Applies imported task list via event handler

## Accessibility and UX notes

- Import and Export are standard buttons (keyboard accessible)
- Controls inherit global focus token styles
- Import action is explicit and user-driven (no automatic file reads)

## Testing coverage

Unit tests cover import/export utilities:

- Payload envelope generation
- Filename generation
- Parsing wrapped and direct arrays
- Invalid input sanitization
- Deterministic fallback behavior
- Descending sort by `createdAt`

Test files:

- `lit/tests/task-transfer-utils.test.ts`
