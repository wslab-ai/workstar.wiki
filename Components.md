# `.workstar` components

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Reactivity](https://github.com/wslab-ai/workstar/wiki/Reactivity) · [Tooling](https://github.com/wslab-ai/workstar/wiki/Build-Tools-and-Editors)

The compiler turns a `.workstar` file into a typed module whose `render(props)` returns a Workstar template. Use a `<script lang="ts">` block for imports, an optional exported `Props` interface or type literal, and per-instance state and functions. Markup follows the script; a final `<style>` block is optional.

```workstar
<script lang="ts">
  import { signal } from 'workstar';

  export interface Props { label: string }

  const count = signal(0);
  function increment() { count.update((value) => value + 1); }
</script>

<button type="button" on:click={increment}>
  {label}: {count.value}
</button>

<style>
  button { font: inherit; }
</style>
```

Each `render` call creates its own local state. Import a TypeScript module when sharing state across instances is intentional. Bindings use supported property paths such as `{label}`, `{count.value}`, or `{row.name}`; arbitrary expressions like `{first + last}` are not accepted in markup. Compute a value in the script and expose a path instead. Text is escaped, and dynamic attributes and URLs are validated.

## Props, children, and composition

Import another `.workstar` file with a relative default import, then use `<Use>`:

```workstar
<script lang="ts">
  import Panel from './panel.workstar';
</script>

<Use component={Panel} eyebrow="Workstar">
  <h2>Hello</h2>
</Use>
```

The child declares `export interface Props { eyebrow: string; children: Template }` and imports `type Template` from `workstar`. It renders `{children}` where the content belongs. Named slots are not supported. Type-check with `npm run check` after changing prop contracts.

## Conditional and repeated markup

```workstar
<script lang="ts">
  import type { Readable } from 'workstar';
  export interface Props {
    ready: Readable<boolean>;
    rows: Readable<Array<{ id: string; label: string }>>;
  }
</script>

<If when={ready.value}>
  <ul><Each each={rows} as="row" key="id"><li>{row.label}</li></Each></ul>
  <Else><p>Loading</p></Else>
</If>
```

`<Else>` belongs inside `<If>`. `<Each>` requires a stable unique key; `key="self"` works for unique primitive values. Keyed rows preserve their DOM identity when reordered. Conditional branches and removed list entries release their subscriptions and listeners.

## Attributes, events, and CSS

Use `href={url}` or `aria-label={label}` for dynamic attributes, and `on:click={handler}` for native DOM events. Use `bind:attrs={record}` only for a plain record of checked HTML attributes; events, styles, refs, and unsafe URLs must be handled explicitly. Prefer native forms and links for actions that should work without JavaScript.

A final `<style>` block is scoped by default. Use `<style global>` for intentional document-wide selectors. The Vite plugin handles CSS during development and build; CLI builds should include the CSS output from `--css` in the page. Dynamic expressions in raw-text elements such as `<script>`, `<style>`, `<title>`, and `<noscript>` are not hydration-safe. Put metadata and script data in the server document layer.

See the [compiler package](https://github.com/wslab-ai/workstar/blob/main/packages/compiler/README.md) and [starter component](https://github.com/wslab-ai/workstar/blob/main/templates/basic/src/views/app.workstar) for working source.
