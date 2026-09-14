# Reactivity

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Components](https://github.com/wslab-ai/workstar/wiki/Components) · [Rendering](https://github.com/wslab-ai/workstar/wiki/Rendering-and-Hydration)

Workstar tracks which signals an effect or computed value reads. Writing a signal schedules dependent effects in a microtask; multiple synchronous writes coalesce. `computed` values are lazy and read-only. `tick()` resolves after the scheduled update microtask.

```ts
import { computed, effect, signal, tick } from "workstar";

const count = signal(0);
const doubled = computed(() => count.value * 2);
const stop = effect(() => {
  console.log(doubled.value);
  return () => {
    /* release resources from this run */
  };
});

count.update((value) => value + 1);
await tick();
stop();
```

`signal(initial)` returns a writable `{ value, update(change) }`. Assigning the same value by `Object.is` does not notify observers. `computed(derive)` returns a read-only `{ value }`; dependencies are tracked when evaluated, and it detaches from sources when it has no observers. `effect(callback)` runs once immediately, reruns after a dependency changes, and returns a disposer. If the callback returns cleanup, Workstar calls it before the next run and on disposal. A circular computed dependency and a reactive update loop throw errors rather than running indefinitely.

`store({ count: 0, label: 'Ready' })` is a shallow reactive record. Each property tracks independently, so an effect reading `state.count` does not rerun for `state.label`. Values must be primitives (`string`, `number`, `boolean`, `bigint`, `null`, or `undefined`); nested objects and changing keys are unsupported. Use separate signals for richer state or model collections with a signal that holds an array and replace its value on updates.

In `html` templates, interpolating a signal, computed value, or function makes that region reactive. In `.workstar` markup, reading `count.value` inside a binding tracks it. Event listeners are native browser events. Dispose an effect you create yourself; `mount()` and `hydrate()` return disposers for their view scopes, while disappearing nested regions clean up their own effects and listeners.
