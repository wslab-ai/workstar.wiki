# Build tools and editor support

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Components](https://github.com/wslab-ai/workstar/wiki/Components) · [Migration](https://github.com/wslab-ai/workstar/wiki/Migration)

The runtime does not require Vite. The `.workstar` compiler runs at build time; use its Vite plugin for in-memory transforms or its CLI to emit TypeScript for another build system. Keep generated files outside authored `src/` and include the output directory in type checking.

## Vite

```ts
// vite.config.ts
import { defineConfig } from "vite";
import { workstar } from "workstar-compiler/vite";

export default defineConfig({ plugins: [workstar()] });
```

Import a `.workstar` component by its relative path. The static starter's [Vite config](https://github.com/wslab-ai/workstar/blob/main/templates/basic/vite.config.ts) and [entry](https://github.com/wslab-ai/workstar/blob/main/templates/basic/src/main.ts) are working examples. During development, the plugin compiles imported components in memory. The starter's `npm run check` uses the CLI to generate TypeScript in ignored `.workstar/` and then runs `tsc`.

## Compiler CLI

```sh
workstar-compile --all src .workstar/generated --css .workstar/styles.css
```

The CLI compiles components under `src` to mirrored paths under `.workstar/generated` and collects CSS in the requested file. Configure your build to compile those generated modules and serve or link the emitted CSS. The Node and Worker starters use this route. The CLI also supports individual files and `--watch`; run `workstar-compile` without arguments to print its usage. Do not import Node-based compiler code into browser bundles.

For TSX/Vue source conversion, use `?workstar` imports with Vite or `workstar-compile --compat` in other builds. The experimental React-style runtime can be wired to other TSX bundlers through aliases and JSX import-source settings; see [migration](https://github.com/wslab-ai/workstar/wiki/Migration) for the exact boundary.

## Editor

Install `wslab-ai.workstar-language` in VS Code for `.workstar` highlighting, embedded TypeScript/CSS scopes, compiler diagnostics, import navigation, and snippets. The [extension README](https://github.com/wslab-ai/workstar/blob/main/editors/vscode/README.md) has setup details. Run the project's `check` command even when the editor shows no diagnostics: it verifies generated component contracts with TypeScript.

## Versions

Use compatible core, router, app, and compiler versions as a tested release set. Published starters pin the versions they use; see the [compatibility contract](https://github.com/wslab-ai/workstar/blob/main/docs/compatibility.md) for supported environments and development-update behavior.
