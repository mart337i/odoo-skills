---
name: odoo-owl
description: Odoo OWL frontend engineering guidance covering components, templates, reactivity, hooks, props, plugins, registries, debugging, assets, and OWL 1/2/3 migration. Use when working with Odoo frontend components, @odoo/owl, static/src JavaScript/XML templates, signals, proxy, props, t-on, t-ref, t-model, registries, plugins, or OWL migrations.
---

# Odoo OWL

Use this skill for OWL frontend work in Odoo addons or standalone Owl applications.

## First Move

Do not assume OWL 3. First detect the actual OWL/Odoo frontend version from local source and project code:

- Odoo version from branch, manifests, docs, or config.
- Local OWL source under `$ODOO_SOURCE` when set, especially `addons/web/static/lib/owl` or equivalent.
- Existing imports from `@odoo/owl`, `owl`, `@web/*`, and local frontend conventions.
- Asset declarations in `__manifest__.py` and existing `static/src/js`, `static/src/xml`, and `static/src/scss` patterns.

Read the matching version guide **before** the shared references. Local exports and the loaded compatibility layer take precedence.

- [Odoo 19 (OWL 2)](../odoo-19.0/references/odoo-19-owl-guide.md): use `useState`, static props, `useRef`, `this.env` and `useService`. Skip `OWL3-*` for OWL 2 work.
- [Odoo 20 (OWL 3)](../odoo-20.0/references/odoo-20-owl-guide.md): use native signals, `useProps` and `usePlugin`. Check the bundle before relying on compatibility names.
- Standalone: check the installed package and compiler. Use `OWL3-*` only for confirmed OWL 3 targets, including migrations to OWL 3.

## Route The Task

- OWL 3 components: use [OWL3-CORE.md](OWL3-CORE.md), [OWL3-TEMPLATES.md](OWL3-TEMPLATES.md), and [OWL3-STATE-LIFECYCLE.md](OWL3-STATE-LIFECYCLE.md).
- Odoo assets: use [ASSETS.md](ASSETS.md). For OWL 3 web clients, also see [OWL3-ODOO-INTEGRATION.md](OWL3-ODOO-INTEGRATION.md).
- Build or review field widgets: use [FIELD-WIDGETS.md](FIELD-WIDGETS.md).
- Migrate OWL 1/2 code toward OWL 3: use [OWL3-MIGRATION.md](OWL3-MIGRATION.md), but verify local compatibility first.
- Review frontend guideline/style concerns: compose with `odoo-code-review`.
- Debug broken Odoo frontend behavior: use [OWL-DEBUGGING.md](OWL-DEBUGGING.md), compose with `odoo` debugging workflow, and inspect browser/asset/test seams.
- Test OWL components, widgets, services, and registries: compose with `odoo-web-testing` and [OWL-TESTING.md](../odoo-web-testing/references/OWL-TESTING.md).

## Always Apply

Keep UI state explicit and reactive. Prefer small components with clear props and events. Avoid mutating props. Clean up listeners and external resources with lifecycle hooks. Treat unsafe HTML as a security boundary. Verify asset bundle registration and template loading before blaming OWL behavior.
