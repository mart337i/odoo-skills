# Odoo 20 OWL Guide

Guide for building OWL (Owl Web Library) components in Odoo 20.

## Table of Contents

- [OWL Overview](#owl-overview)
- [Component Structure](#component-structure)
- [Hooks](#hooks)
- [Services](#services)
- [Public Website Interactions](#public-website-interactions)
- [State Management](#state-management)
- [QWeb Templates](#qweb-templates)
- [Translations](#translations)

---

## OWL Overview

OWL is a JavaScript framework for building web UI components in Odoo.

Odoo 20 uses **OWL 3**. Check `addons/web/static/lib/owl/owl.js` and `addons/web/static/src/owl2/owl3_compatibility_layer.js` in the target checkout. The bundle exposes legacy `props`, `plugin` and `status` names; standalone OWL 3 beta.3 does not. Use `useProps`, `usePlugin` and scope APIs for new code.

### Odoo 20 Web Client Notes

- Font Awesome icons have been replaced by Material Symbols in the Odoo 20 UI. Before adding or migrating an icon, inspect the target component/template for the supported icon syntax instead of copying older `fa-*` classes.
- Offline mode can create, edit, archive, unarchive, and delete records, and can reuse previous searches. Custom components that write data should handle RPC failure/retry states and avoid assuming a write either succeeded immediately or failed permanently.
- Push notifications no longer use Firebase; they use Odoo's internal push tooling. Do not add Firebase dependencies for 20.0 notifications without verifying the target app still requires them.
- Many2one fields have improved backend synchronization and large-list behavior. Custom field widgets should pass dynamic `domain` and `context` through the standard props and verify the saved backend value after onchange/save.

### Key Concepts

| Concept       | Description                |
| ------------- | -------------------------- |
| **Component** | Reusable UI building block |
| **State**     | Reactive data              |
| **Props**     | Component properties       |
| **Hooks**     | Lifecycle functions        |
| **Template**  | QWeb template              |

---

## Component Structure

### Basic Component

```javascript
import { Component, signal, t, useProps } from "@odoo/owl";
import { _t } from "@web/core/l10n/translation";
import { standardWidgetProps } from "@web/views/widgets/standard_widget_props";

export class MyComponent extends Component {
  static template = "my_module.MyComponent";
  props = useProps({
    ...standardWidgetProps,
    value: t.string().optional(),
  });
  message = signal(_t("Welcome"));
}
```

### Register a View Widget

In the same module, register a descriptor. The view passes `record` and `readonly` and calls the descriptor's `extractProps` with the parsed widget info.

```javascript
import { registry } from "@web/core/registry";

registry.category("view_widgets").add("my_component", {
  component: MyComponent,
  extractProps: ({ options }) => ({ value: options.value }),
});
```

### Use in View

```xml
<widget name="my_component" options="{'value': 'Hello'}"/>
```

---

## Hooks

Odoo's compatibility layer rejects static `props` and `defaultProps`. Use `useProps` with `.optional()` or `.optional(defaultValue)`. `useEffect` tracks reactive reads; `useLayoutEffect` with a dependency function is a migration shim.

### Setup Hook

Declare refs in class fields. Register lifecycle callbacks in `setup()` so OWL can bind method references to the component. Pair this ref with `<input t-ref="this.input"/>`:

```javascript
import { onMounted, onWillDestroy, onWillStart, onWillUnmount, signal } from "@odoo/owl";
```

```javascript
input = signal.ref();

setup() {
    onMounted(() => this.input()?.focus());
}
```

### Lifecycle Hooks

| Hook              | When                  |
| ----------------- | --------------------- |
| `setup()`         | Component creation    |
| `onWillStart()`   | Before render (async) |
| `onMounted()`     | After render          |
| `onWillUnmount()` | Before DOM removal    |
| `onWillDestroy()` | Even if never mounted |
| `onWillPatch()`   | Before update         |
| `onPatched()`     | After update          |

`onWillStart` receives the scope. Await `scope.run` before writing results (see [Data Loading Component](#data-loading-component)). Use `onWillDestroy` for cleanup that must run even before mount.

---

## Services

The web client provides these plugins. Compatibility adapters such as `useService("orm")` and `useService("action")` still exist. Prefer the native plugins in new code.

For debug and viewport state, use `usePlugin(DebugModePlugin).isActive()` and the `isSmall` signal on `usePlugin(UIPlugin)` rather than `env.debug` or `env.isSmall`.

### Web Client Plugins

```javascript
import { usePlugin } from "@odoo/owl";
import { ORM } from "@web/core/orm_plugin";
import { ActionPlugin } from "@web/webclient/actions/action_plugin";
import { DialogPlugin } from "@web/core/dialog/dialog_plugin";
import { NotificationPlugin } from "@web/core/notifications/notification_plugin";
```

```javascript
setup() {
    this.orm = usePlugin(ORM);
    this.action = usePlugin(ActionPlugin);
    this.dialog = usePlugin(DialogPlugin);
    this.notification = usePlugin(NotificationPlugin);
}
```

`rpc`, `router`, `user` and `company` are not services. Import the router and user directly; read the current company from the user when needed.

```javascript
import { router } from "@web/core/browser/router";
import { user } from "@web/core/user";

const company = user.activeCompany;
```

### ORM Plugin

```javascript
// Component methods: search returns IDs; read and searchRead return records.
async loadActive() {
    const ids = await this.orm.search("my.model", [["active", "=", true]]);
    return this.orm.read("my.model", ids, ["name", "value"]);
}

async editExample() {
    const [id] = await this.orm.create("my.model", [{ name: "Test" }]);
    await this.orm.write("my.model", [id], { name: "Updated" });
    await this.orm.unlink("my.model", [id]);
}
```

### Controller RPC

```javascript
import { rpc } from "@web/core/network/rpc";

export function loadData() {
    return rpc("/my/controller", { param: "value" });
}
```

### Action Plugin

```javascript
openRecords() {
    return this.action.doAction({
        type: "ir.actions.act_window",
        res_model: "my.model",
        views: [[false, "list"], [false, "form"]],
    });
}
```

### Dialog Plugin

```javascript
openDialog() {
    this.dialog.add(MyDialog, {
        title: _t("My Dialog"),
        confirm: () => this.confirm(),
    });
}
```

### Notification Plugin

```javascript
notifySuccess() {
    this.notification.add(_t("Success!"), { type: "success" });
}
```

---

## Public Website Interactions

Odoo 20 public website JavaScript no longer targets the old public-widget stack. Migrate code using `@web/legacy/js/public/public_widget`, `@web/legacy/js/public/minimal_dom`, `publicWidget.Widget.extend(...)`, or `root.widget` to `Interaction` classes.

```javascript
import { registry } from "@web/core/registry";
import { Interaction } from "@web/public/interaction";

export class MyPublicInteraction extends Interaction {
    static selector = ".my_public_selector";
    dynamicContent = {
        _root: { "t-on-click": this.onClick },
    };

    onClick() {
        // Handle public-page interaction
    }
}

registry.category("public.interactions").add("my_module.my_public_interaction", MyPublicInteraction);
```

Use helpers from `@web/public/utils` where the public website layer exposes them instead of reusing old legacy DOM utilities.

---

## State Management

### Signals and Computed State

```javascript
import { computed, signal } from "@odoo/owl";
```

```javascript
count = signal(0);
double = computed(() => this.count() * 2);

increment() {
    this.count.set(this.count() + 1);
}
```

### Signals in Templates

```xml
<div t-out="this.count()"/>
<div t-out="this.double()"/>
<button t-on-click="this.increment">+</button>
```

---

## QWeb Templates

### Basic Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
    <t t-name="my_module.MyComponent">
        <div class="my_component">
            <h1 t-out="this.props.value"/>
            <p t-out="this.message()"/>
        </div>
    </t>
</templates>
```

### Event Handlers

```xml
<button t-on-click="this.increment">Increment</button>
```

### Loops and Conditions

```xml
<t t-name="my_module.DataComponent">
    <div t-if="!this.records().length">No records</div>
    <div t-foreach="this.records()" t-as="record" t-key="record.id">
        <span t-out="record.name"/>
    </div>
</t>
```

---

## Translations

### Translate in JavaScript

```javascript
import { _t } from "@web/core/l10n/translation";
```

In a component with `message = signal("")`, translate when setting the message:

```javascript
greet(name) {
    this.message.set(name ? _t("Hello %(name)s", { name }) : _t("Hello World"));
}
```

### Translate in Template

```xml
<!-- Static template text is translated automatically. -->
<span>Hello World</span>
<span t-out="this.message()"/>
```

---

## Examples

### Counter Component

```javascript
import { Component, signal } from "@odoo/owl";

export class Counter extends Component {
  static template = "my_module.Counter";

  count = signal(0);

  increment() {
    this.count.set(this.count() + 1);
  }

  decrement() {
    this.count.set(this.count() - 1);
  }
}
```

```xml
<templates xml:space="preserve">
    <t t-name="my_module.Counter">
        <div class="counter">
            <button class="btn btn-secondary" t-on-click="this.decrement">-</button>
            <span t-out="this.count()"/>
            <button class="btn btn-secondary" t-on-click="this.increment">+</button>
        </div>
    </t>
</templates>
```

### Data Loading Component

```javascript
import { Component, onWillStart, signal, usePlugin } from "@odoo/owl";
import { ORM } from "@web/core/orm_plugin";

export class DataComponent extends Component {
  static template = "my_module.DataComponent";
  records = signal([]);

  setup() {
    const orm = usePlugin(ORM);
    onWillStart(async (scope) => {
      const records = await scope.run(() => orm.searchRead("my.model", [], ["name"], { limit: 10 }));
      this.records.set(records);
    });
  }
}
```

---

## Best Practices

### Use Hooks for Side Effects

```javascript
setup() {
    onMounted(() => {
        // Side effects here
    });
}
```

### Cleanup Resources

```javascript
setup() {
    onWillUnmount(() => {
        // Cleanup here
    });
}
```

### Avoid Direct DOM Manipulation

Use templates and reactive state instead.

### Split Components

Keep components small and focused.

```javascript
// Good: Small focused component
export class UserName extends Component {
  static template = "my_module.UserName";
}

// Bad: Large monolithic component
export class Everything extends Component {
  static template = "my_module.Everything";
}
```

---

## References

- [Odoo 20 OWL components](https://www.odoo.com/documentation/20.0/developer/reference/frontend/owl_components.html)
- [Bundled OWL](https://github.com/odoo/odoo/blob/20.0/addons/web/static/lib/owl/owl.js) · [View widget loader](https://github.com/odoo/odoo/blob/20.0/addons/web/static/src/views/widgets/widget.js) · [ORM plugin](https://github.com/odoo/odoo/blob/20.0/addons/web/static/src/core/orm_plugin.js)
