# GNOME Platform

The primary platform implementation using GTK4 and libadwaita.

## Structure

```
src/platform/gnome/
├── actions/      # GAction implementations
├── views/       # GTK widget implementations
├── widgets/      # .ui UI templates
└── persistence/ # File-based storage
```

## Key Concepts

- **Actions**: Use GNOME's `GAction` system
- **Views**: Extend GTK widgets to display tasks
- **Widgets**: GTK4 `.ui` templates
- **Persistence**: JSON file in user data directory

## Adding Features

### New Action

Create `src/platform/gnome/actions/my-action.ts`, register in `actions/index.ts`.

### New View

Create `src/platform/gnome/views/my-view.ts`, extend GTK widget, export in `views/index.ts`.

### New UI Template

1. Create `.ui` file in `widgets/`
2. Add to `widgets/meson.build`
3. Update `.gresource.xml.in`

## Rules

- **DO NOT** import GTK/Adw/Gio in `src/core/` or `src/hooks/`
- Keep platform code in `src/platform/gnome/`
