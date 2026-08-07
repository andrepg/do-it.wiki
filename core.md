# Shared Types and Utils

This document describes the root-level shared types and the `src/utils/` helpers.

## Shared Types (`src/*.ts`)

Root-level files define the application's shared contracts:

- `app.types.ts` - Core types (`ITask`, `ITaskView`, sorting options)
- `app.enums.ts` - Enums (`SortingField`, `SortingStrategy`, `AppSignals`, `ActionNames`, `WidgetIds`)
- `app.strings.ts` - Localized strings loaded through gettext
- `app.static.ts` - Static configuration
- `app.wrapper.ts` - `DoitApplication` lifecycle and global action registration
- `app.entrypoint.ts` - Application entry point

## Managers (`src/managers/`)

### project-manager.ts

Discovers task groups from the task store and emits signals when projects change.

## Utils (`src/utils/`)

### settings.ts

Access to `Gio.Settings` backed by the application schema. Exposes typed getters/setters:

```typescript
const settings = get_settings();
settings.get_int('window-width');
settings.set_string('sorting-mode', SortingField.byTitle);
```

### sort.ts

Pure comparator factories for task sorting. Comparators operate on `ITaskView`:

- `create_comparator(extractors, strategy)`
- `sort_by_date(strategy)`, `sort_by_status(strategy)`, `sort_by_title(strategy)`
- `sort_by_project(strategy)`, `sort_by_project_name(strategy)`

### tasks.sort.ts

Sorting preferences orchestration built on `sort.ts` and `settings.ts`:

- `sort_by(field, strategy)` - builds a comparator from a `SortingField`
- `retrieve_sort_preferences()` - reads persisted mode/strategy
- `persist_sort_preferences(field, strategy)` - saves mode/strategy

### log-manager.ts

Development-only logging helpers: `log()`, `warn()`, `error()`.

### application.js

Build-time generated file (via `meson.build` `configure_file`) exposing the application id, name, resource path, and template-path helpers.
