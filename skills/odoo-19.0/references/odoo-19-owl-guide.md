# Odoo 19 OWL Guide

Odoo 19 bundles **OWL 2**. Check `addons/web/static/lib/owl/owl.js` for the installed exports. Use `useState`/`reactive`, static props and the component environment here; OWL 3 signals, `computed` and plugins are not available.

## Table of Contents

- [OWL Overview](#owl-overview)
- [Component Structure](#component-structure)
- [Hooks](#hooks)
- [Services](#services)
- [State Management](#state-management)
- [QWeb Templates](#qweb-templates)
- [Translations](#translations)

---

## OWL Overview

OWL is a JavaScript framework for building web UI components in Odoo.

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
import { Component, useState } from "@odoo/owl";
import { _t } from "@web/core/l10n/translation";
import { standardWidgetProps } from "@web/views/widgets/standard_widget_props";

export class MyComponent extends Component {
  static template = "my_module.MyComponent";
  static props = {
    ...standardWidgetProps,
    value: { type: String, optional: true },
  };

  setup() {
    this.state = useState({ message: _t("Welcome") });
  }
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

### Setup Hook

Call `useService()` in `setup()`. It needs `component.env`, but `useComponent()` cannot return the instance until construction finishes. `useState()` also works in class fields.

```javascript
import { onMounted, onWillDestroy, onWillStart, onWillUnmount, useEffect, useRef, useState } from "@odoo/owl";
import { useService } from "@web/core/utils/hooks";
```

```javascript
setup() {
    // Initialize state
    this.state = useState({ count: 0 });

    // Call services
    this.orm = useService("orm");
    this.action = useService("action");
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

### Refs and Effects

Pair `useRef("input")` with `<input t-ref="input"/>`. Rendering tracks reads of reactive state. For `useEffect(effect, computeDependencies)`, explicitly return the dependency array; the effect may return a cleanup function.

```javascript
setup() {
    this.input = useRef("input");
    onMounted(() => this.input.el?.focus());
}
```

Use `onWillDestroy` for work started before mount. `onWillStart` receives no arguments; guard writes after `await` (see [Data Loading Component](#data-loading-component)). Use `onError` for descendant render errors.

---

## Services

### Common Services

| Service        | Description         |
| -------------- | ------------------- |
| `orm`          | Database operations |
| `action`       | Execute actions     |
| `dialog`       | Show dialogs        |
| `notification` | Show notifications  |

`rpc`, `router`, `user` and `company` are not services. Import the router and user directly; read the current company from the user when needed.

```javascript
import { router } from "@web/core/browser/router";
import { user } from "@web/core/user";

const company = user.activeCompany;
```

### Use Service

```javascript
setup() {
    this.orm = useService("orm");
    this.action = useService("action");
    this.dialog = useService("dialog");
    this.notification = useService("notification");
}
```

### ORM Service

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

### Action Service

```javascript
openRecords() {
    return this.action.doAction({
        type: "ir.actions.act_window",
        res_model: "my.model",
        views: [[false, "list"], [false, "form"]],
    });
}
```

### Dialog Service

```javascript
openDialog() {
    this.dialog.add(MyDialog, {
        title: _t("My Dialog"),
        confirm: () => this.confirm(),
    });
}
```

### Notification Service

```javascript
notifySuccess() {
    this.notification.add(_t("Success!"), { type: "success" });
}
```

---

## State Management

### useState

```javascript
setup() {
    this.state = useState({
        count: 0,
        name: "",
    });
}

increment() {
    this.state.count++;
}
```

### useState in Template

```xml
<div t-out="state.count"/>
<button t-on-click="increment">+</button>
```

### Computed State

Use a getter on the counter above and render it with `<span t-out="double"/>`.

```javascript
get double() {
    return this.state.count * 2;
}
```

---

## QWeb Templates

### Basic Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
    <t t-name="my_module.MyComponent" owl="1">
        <div class="my_component">
            <h1 t-out="props.value"/>
            <p t-out="state.message"/>
        </div>
    </t>
</templates>
```

### Event Handlers

```xml
<button t-on-click="increment">Increment</button>
```

### Loops and Conditions

```xml
<t t-name="my_module.DataComponent">
    <div t-if="!state.records.length">No records</div>
    <div t-foreach="state.records" t-as="record" t-key="record.id">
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

In a component with `this.state = useState({ message: "" })`, translate when setting the message:

```javascript
greet(name) {
    this.state.message = name ? _t("Hello %(name)s", { name }) : _t("Hello World");
}
```

### Translate in Template

```xml
<!-- Static template text is translated automatically. -->
<span>Hello World</span>
<span t-out="state.message"/>
```

---

## Examples

### Counter Component

```javascript
import { Component, useState } from "@odoo/owl";

export class Counter extends Component {
  static template = "my_module.Counter";
  static props = {};

  setup() {
    this.state = useState({ count: 0 });
  }

  increment() {
    this.state.count++;
  }

  decrement() {
    this.state.count--;
  }
}
```

```xml
<templates xml:space="preserve">
    <t t-name="my_module.Counter" owl="1">
        <div class="counter">
            <button class="btn btn-secondary" t-on-click="decrement">-</button>
            <span t-out="state.count"/>
            <button class="btn btn-secondary" t-on-click="increment">+</button>
        </div>
    </t>
</templates>
```

### Data Loading Component

```javascript
import { Component, onWillStart, status, useState } from "@odoo/owl";
import { useService } from "@web/core/utils/hooks";

export class DataComponent extends Component {
  static template = "my_module.DataComponent";
  static props = {};

  setup() {
    this.orm = useService("orm");
    this.state = useState({ records: [] });
    onWillStart(async () => {
      const records = await this.orm.searchRead("my.model", [], ["name"], { limit: 10 });
      if (status(this) === "new") { // still awaiting the first render
        this.state.records = records;
      }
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

- [Odoo 19 OWL components](https://www.odoo.com/documentation/19.0/developer/reference/frontend/owl_components.html)
- [Bundled OWL](https://github.com/odoo/odoo/blob/19.0/addons/web/static/lib/owl/owl.js) · [View widget loader](https://github.com/odoo/odoo/blob/19.0/addons/web/static/src/views/widgets/widget.js) · [ORM service](https://github.com/odoo/odoo/blob/19.0/addons/web/static/src/core/orm_service.js)
