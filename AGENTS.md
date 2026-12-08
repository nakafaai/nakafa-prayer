# Nakafa Prayer Agent Guide

Build for longevity. Keep the app small, readable, and easy to verify.

- Read nearby code before editing.
- Prefer direct Swift and Apple frameworks over wrappers.
- Keep hand-written modules focused at a target of 300 non-doc lines or less, with an organization-wide hard limit of 500 non-doc lines (excluding generated files). Before splitting a module, identify its Module, Interface, Implementation, Seam, Depth, Leverage, and Locality, and decompose by real capability into deep modules that pass the deletion test rather than cutting files mechanically.
- Add Swift documentation comments (`///`) to public APIs and non-obvious app services.
- If JavaScript or TypeScript is added later, document public APIs with JSDoc.
- Use stable IDs for settings, prayers, and localization keys.
- Do not add Electron, Tauri, or TypeScript runtime code to the macOS app.
- Keep user data local. Location must never leave the device.
- Run `swift test` after core changes.
- Run `swift build` after app changes.
- Do not commit or push unless explicitly asked.
