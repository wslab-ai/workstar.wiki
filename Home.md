# Workstar wiki

Documentation for the Workstar **0.2.1** release set. Workstar is a TypeScript UI framework with a small reactive DOM runtime, an optional `.workstar` component compiler, server rendering and hydration, URL matching, and a Fetch-native application layer. Its packages can be used separately. The default component format is `.workstar`; React-style TSX and Vue source support is experimental and has defined limits.

## Start here

1. [Install and choose a starter](https://github.com/wslab-ai/workstar/wiki/Getting-Started) — static browser app, Node.js SSR, or Cloudflare Worker SSR.
2. [Write a component](https://github.com/wslab-ai/workstar/wiki/Components) — props, composition, controls, events, and styles.
3. [Understand reactivity](https://github.com/wslab-ai/workstar/wiki/Reactivity) — signals, computed values, effects, and shallow stores.
4. [Render and hydrate](https://github.com/wslab-ai/workstar/wiki/Rendering-and-Hydration) — browser templates, SSR, safe attributes, and hydration.

## Build an application

- [Routing](https://github.com/wslab-ai/workstar/wiki/Routing) — matching URLs and generating native links.
- [Pages and forms](https://github.com/wslab-ai/workstar/wiki/Pages-and-Forms) — Fetch-native page handlers and POST actions.
- [Build tools and editors](https://github.com/wslab-ai/workstar/wiki/Build-Tools-and-Editors) — Vite, compiler CLI, other bundlers, and VS Code.
- [Deploy](https://github.com/wslab-ai/workstar/wiki/Deployment) — static assets, Node.js, and Workers.
- [Migrate existing components](https://github.com/wslab-ai/workstar/wiki/Migration) — opt-in conversion and experimental React runtime compatibility.
- [API reference](https://github.com/wslab-ai/workstar/wiki/API-Reference) — package entry points and public exports.
- [Troubleshoot and verify](https://github.com/wslab-ai/workstar/wiki/Troubleshooting) — common failures and checks.

The [compatibility contract](https://github.com/wslab-ai/workstar/blob/main/docs/compatibility.md) defines supported environments, the [foreign-component guide](https://github.com/wslab-ai/workstar/blob/main/docs/foreign-components.md) lists precise TSX/Vue syntax and limits, and the [architecture notes](https://github.com/wslab-ai/workstar/blob/main/docs/architecture.md) explain package boundaries. If a wiki example and a package's TypeScript exports disagree, the exports for the installed version are authoritative. [Report a documentation issue](https://github.com/wslab-ai/workstar/issues).
