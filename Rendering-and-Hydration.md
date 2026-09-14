# Rendering and hydration

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Components](https://github.com/wslab-ai/workstar/wiki/Components) · [Pages and forms](https://github.com/wslab-ai/workstar/wiki/Pages-and-Forms)

Use `.workstar` components for ordinary pages. The `html` tagged template is the low-level composition API and an escape hatch when building a view in TypeScript.

```ts
import { attr, html, mount, on, signal } from "workstar";

const count = signal(0);
const view = html`<button
  type="button"
  ${on("click", () => count.update((value) => value + 1))}
  ${attr("aria-label", () => `Count ${count.value}`)}
>
  Count: ${count}
</button>`;

const host = document.querySelector("#app");
if (!host) throw new Error("Missing #app");
const dispose = mount(host, view);
// Call dispose() when this view is no longer needed.
```

Child interpolations treat strings as text, not HTML. An interpolation inside an opening tag must be an explicit directive: `attr(name, value)`, `attrs(record)`, `on(event, listener)`, `elementRef(callback)`, or `textareaValue(value)` for a `<textarea>` opening tag. `attrs` accepts a checked plain record; it rejects handlers, styles, refs, and unsafe URLs. Use a function interpolation for conditional or calculated content, and `repeat(source, key, view)` for keyed lists. `repeat` keys must be unique strings or finite numbers, and its view callback receives a readable signal for the current item.

```ts
import { html, repeat, signal } from "workstar";

const rows = signal([{ id: "a", label: "First" }]);
const list = html`<ul>
  ${repeat(
    rows,
    (row) => row.id,
    (row) => html`<li>${() => row.value.label}</li>`,
  )}
</ul>`;
```

## Server output

`renderToString(view)` from `workstar/server` produces escaped HTML with markers for dynamic regions. For manual SSR, place that output in a host element in your HTML document. The Node and Worker starters use `workstar-app` to construct the document instead.

```ts
import { renderToString } from "workstar/server";

const body = `<div id="app">${renderToString(view)}</div>`;
```

## Attach browser behavior

Build the **same view from the same initial data** in the browser and call `hydrate(host, view)` from `workstar`. It attaches to server markers without replacing the initial DOM and returns a disposer. A dynamic-content mismatch throws; fix the server/client data or template rather than discarding the server HTML. Keep dynamic content out of raw-text elements (`script`, `style`, `textarea`, `title`, and `noscript`), where parsing does not preserve markers. Use native form controls for editable values and put page metadata in the document layer.

`mount(host, view)` replaces the host's content; `hydrate(host, view)` requires compatible server markup already inside it. Neither function sets up application routing, data loading, or server actions. See [routing](https://github.com/wslab-ai/workstar/wiki/Routing) and [pages and forms](https://github.com/wslab-ai/workstar/wiki/Pages-and-Forms) for those concerns.
