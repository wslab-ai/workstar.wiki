# Migrating existing components

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Tooling](https://github.com/wslab-ai/workstar/wiki/Build-Tools-and-Editors) · [Compatibility details](https://github.com/wslab-ai/workstar/blob/main/docs/foreign-components.md)

Workstar has **two different experimental paths** for existing frontend source. Neither promises full React or Vue compatibility, and source conversion is different from runtime compatibility. Keep the existing application and its normal build available while verifying an alternative Workstar build.

| Path                              | What it does                                                                  | Main boundary                                                                                      |
| --------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Source conversion                 | Compiles supported stateless `.tsx` and `.vue` components to Workstar modules | Limited syntax; no React hooks, Context, Vue control directives, or third-party runtime components |
| React-style runtime compatibility | Maps React TSX imports and JSX output to Workstar-backed client runtime       | Experimental client rendering; incomplete React/Router semantics and DOM identity                  |

## Audit first

```sh
workstar-compile --compat-audit src
```

The report lists production `.tsx` and `.vue` files that currently convert and the first unsupported construct for files that do not. It reads source without emitting files and excludes files named `*.test`, `*.spec`, or `*.stories`. A successful audit does **not** prove that the whole application runs; follow it with type checking, a production build, and browser tests of real user journeys.

## Opt in by component

With the Vite plugin, import a supported component using `?workstar` from a `.workstar` component, then render it with `<Use component={LegacyButton} ... />`. The generated module imports Workstar, not React or Vue. A local TSX import tree can convert when every component in it fits the supported subset. For another bundler, compile each supported source using `workstar-compile --compat source.tsx generated.ts`; the CLI emits a typed Workstar module. Include emitted Vue CSS in your page.

`workstar({ foreign: 'automatic' })` converts ordinary TSX/Vue imports under `src` and recognizes a conventional `createRoot(...).render(...)` entry. It still uses the limited source-conversion subset; unsupported files fail compilation. An application using React hooks or React Router should use a different path.

## Try the React-style runtime

`workstar({ foreign: 'runtime' })` redirects React imports and automatic JSX output to Workstar compatibility modules for an unchanged React-style TSX source tree. It currently implements selected hooks, Context, root mounting, and a limited React Router surface. It is client-rendered, and state updates can redraw the root. Native events replace React SyntheticEvents; portals, error boundaries, general third-party React libraries, and many other APIs remain unsupported. Test form focus, selection, routing, cleanup, and performance against the original app.

For a non-Vite TSX bundler, map `react` to `workstar/compat/react`, `react-dom/client` to `workstar/compat/react/client`, and `react-router` to `workstar/compat/react-router`, with automatic JSX import source `workstar/compat/react`. The exact alias syntax belongs to your bundler. These modules have no Vite dependency, but an application's other packages may still require React at runtime. Inspect the final bundle and run browser tests before claiming a runtime-free migration.

The [foreign-component compatibility guide](https://github.com/wslab-ai/workstar/blob/main/docs/foreign-components.md) is the authoritative list of supported syntax, events, verification commands, and current limitations.
