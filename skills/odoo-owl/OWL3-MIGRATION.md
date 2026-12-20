# OWL 1/2 To OWL 3 Migration

Start with the version guides: [Odoo 19 (OWL 2)](../odoo-19.0/references/odoo-19-owl-guide.md) is a source for migration, not an OWL 3 target. For [Odoo 20 (OWL 3)](../odoo-20.0/references/odoo-20-owl-guide.md), check the bundled library and `addons/web/static/src/owl2/owl3_compatibility_layer.js`. The checklist targets native OWL 3, not temporary shims.

## Migration Workflow

1. Detect current OWL version and target OWL version.
2. Inspect existing imports, compatibility helpers, and local migration scripts.
3. Identify component patterns: state, props, env/services, refs, model bindings, lifecycle hooks, template expressions.
4. Convert one vertical slice at a time.
5. Prefer semantic conversions over blind search/replace when state or lifecycle changes are involved.
6. Run the repo's frontend tests/assets build/module update after user confirmation where needed.

## Breaking Changes Checklist

State and reactivity:

- `useState` removed; replace with `proxy` or `signal` depending on state shape.
- `reactive` removed; replace simple one-argument usage with `proxy`.
- `reactive(value, callback)` usually becomes `proxy` plus `useEffect`, `effect`, or better, `computed`.
- `useEffect` no longer takes a dependency function/array; dependencies are tracked by reactive reads.
- Derived state should usually become `computed` instead of `useEffect`.

Props:

- Declare `props = useProps(schema)` or use `useProps.static(key, type)` for identity-stable props.
- Move static `defaultProps` to `.optional(value)`. OWL 3 calls function defaults as factories: use `t.function().optional(() => callback)` to keep the callback itself.
- Read `this.props.key` inside `computed` to track changes instead of copying the value once.
- Props are readonly from the child perspective.

Environment and services:

- Replace `this.env` and sub-environments with app plugins or `providePlugins([SomePlugin])` in an ancestor. Consume with `usePlugin(SomePlugin)`.
- Odoo 20 bridges `this.env`, `useEnv`, `useSubEnv`, `useLayoutEffect`, `onWillRender` and `useComponent`. Its bundle also exposes `props`, `plugin` and `status`; don't rely on these names in standalone beta.3.

Templates:

- Rendering context generally requires `this.` for component properties/methods.
- Use `t-out` and `t-call-slot`. The Odoo 20 compiler still accepts deprecated `t-esc` and `t-slot`; standalone beta.3 rejects them.
- Be careful when replacing `t-esc` in code that may run temporarily on OWL 2 and output objects.
- `t-call` has stricter usage; verify local target syntax.
- `t-portal` removed; use supported portal APIs/components for target version.

Refs and form bindings:

- `t-ref` takes a signal or resource.
- Replace `useRef("name")` with `someRef = signal.ref()` and `t-ref="this.someRef"`.
- Read refs with `this.someRef()`.
- Use `Resource` for refs inside loops.
- `t-model` takes a signal in OWL 3; adapt readers/writers accordingly.

Lifecycle:

- `onWillUpdateProps` is still exported in Odoo 20 and deprecated in standalone beta.3. Prefer `computed` or `useEffect` and guard async writes with the [scope](OWL3-STATE-LIFECYCLE.md#async-cancellation).
- `onWillRender` removed; use `computed` for precomputed values or a proper mounted/effect hook for side effects.
- `onRendered` removed; use `onMounted` or `onPatched` depending on intent.
- `this.render` removed; use reactive state instead of forced rendering.
- `useExternalListener` renamed/replaced by `useListener`, with changed semantics.
- `useComponent` removed; return explicit hook state or use props/plugins directly.

## Conversion Examples

`useState` to `proxy`:

```js
// OWL 2
this.state = useState({ value: 1 });

// OWL 3
this.state = proxy({ value: 1 });
```

Forced render to signal:

```js
// OWL 2
value = 1;
increment() {
  this.value++;
  this.render();
}

// OWL 3
value = signal(1);
increment() {
  this.value.set(this.value() + 1);
}
```

Static props to `useProps()` (import `t` and `useProps` from `@odoo/owl`):

```js
props = useProps({
  name: t.string(),
  visible: t.boolean().optional(true),
});
```

Ref migration:

```js
// OWL 3
divRef = signal.ref();

setup() {
  onMounted(() => {
    console.log(this.divRef());
  });
}
```

```xml
<div t-ref="this.divRef"/>
```

## Migration Review Risks

High-risk conversions:

- env/service replacement, because it changes shared-state architecture.
- `reactive(value, callback)` with side effects or derived state.
- async `onWillUpdateProps` replacements without cancellation.
- forced render removal when the underlying state is not reactive.
- refs and model bindings in loops or external-library integrations.
- event handlers relying on old binding behavior.

Low-risk conversions:

- `t-esc` to `t-out` when target is OWL 3 only.
- `useState` to `proxy` for simple object state.
- `useExternalListener` to `useListener` when target signature is verified.

## Output For Migration Reviews

When reviewing or planning a migration, return:

- Current OWL version evidence.
- Target OWL version evidence.
- Files/patterns affected.
- Mechanical changes possible.
- Manual changes requiring design judgement.
- Verification seams: tests, assets, module update, browser checks.
