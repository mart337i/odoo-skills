# OWL 3 Core

For addons read the version guide first: [Odoo 19 (OWL 2)](../odoo-19.0/references/odoo-19-owl-guide.md) uses static props, `useState` and services; [Odoo 20 (OWL 3)](../odoo-20.0/references/odoo-20-owl-guide.md) uses the APIs below.

The Odoo 20 bundle also exports `props`, `plugin` and `status`. [Standalone OWL 3 beta.3](https://github.com/odoo/owl/blob/v3.0.0-beta.3/packages/owl-runtime/src/index.ts) exports `useProps`, `usePlugin` and `STATUS` instead. Check the installed exports before using aliases or status constants.

## What OWL Is

OWL is a class-based UI framework built by Odoo. OWL 3 uses:

- signal-based reactivity
- class components
- XML/QWeb-style templates
- async rendering
- plugins for shared state/services
- no mandatory toolchain for native ES module usage

## Main Exports

Core:

- `App`: OWL application root manager.
- `Component`: base class for components.
- `Suspense`: fallback rendering while descendant async `onWillStart` is pending.
- `ErrorBoundary`: fallback rendering when descendants throw.
- `Portal`: render content elsewhere in the DOM.
- `mount`: mount a root component.
- `xml`: define inline templates.
- `useProps`: declare and validate component props.
- `useScope`: capture the active scope; read `scope.status` or call `scope.isDestroyed()`.

Reactivity:

- `signal`: reactive value.
- `computed`: lazily-evaluated derived value.
- `proxy`: reactive object/array/map/set proxy.
- `effect`: side effect that reruns when dependencies change.
- `markRaw`, `toRaw`, `untrack`: reactivity escape hatches.

Plugins and lifetime:

- `Plugin`: base class for shared state/logic.
- `usePlugin`: consume a provided plugin.
- `providePlugins`: provide plugins to a subtree.
- `Scope`: lifetime handle for components and plugins.

Collections and utilities:

- `Registry`: ordered reactive key-value collection.
- `Resource`: ordered reactive set-like collection.
- `EventBus`, `markup`, `batched`, `whenReady`.

## Components

Components subclass `Component` and usually define:

- `static template`: template name or inline `xml` template.
- `static components`: child component registry used by the template.
- reactive fields such as `signal`, `computed`, or `proxy`.
- `setup()`: hook registration and initialization.
- methods called by templates/events.

Example:

```js
import { Component, signal, xml } from "@odoo/owl";

class Counter extends Component {
  static template = xml`
    <button t-on-click="this.increment">
      <t t-out="this.count()"/>
    </button>`;

  count = signal(0);

  increment() {
    this.count.set(this.count() + 1);
  }
}
```

## Composition

Register child components with `static components` and use capitalized tags in templates.

```js
class Parent extends Component {
  static template = xml`<Child value="1"/>`;
  static components = { Child };
}
```

Use `t-component` only for dynamic component classes, and keep that dynamic choice explicit and testable.

## Props

Props belong to the parent. Read changing values through `this.props` after declaring `props = useProps(...)`. Use `useProps.static(key, type)` only when the prop's identity cannot change.

Typed props are validated in dev mode. Use `.optional()` or `.optional(defaultValue)` on the validator:

```js
import { Component, t, useProps } from "@odoo/owl";

class ProductList extends Component {
  props = useProps({
    items: t.array(t.object({ id: t.number(), label: t.string() })),
    onSelect: t.function().optional(),
  });
}
```

To read or forward slots explicitly, include `slots: t.object().optional()` in the schema.

## Plugins Replace Env In OWL 3

Native OWL 3 uses plugins for shared state. Odoo 20 retains `this.env` through its compatibility layer. Provide a plugin at app startup or in an ancestor before consuming it:

```js
import { Component, Plugin, providePlugins, signal, usePlugin, xml } from "@odoo/owl";

class Notifications extends Plugin {
  items = signal.Array([]);

  add(message) {
    this.items().push({ id: Date.now(), message });
  }
}

class Header extends Component {
  static template = xml`<span t-out="this.notifications.items().length"/>`;
  notifications = usePlugin(Notifications);
}

class Root extends Component {
  static components = { Header };
  static template = xml`<Header/>`;
  setup() {
    providePlugins([Notifications]);
  }
}
```
