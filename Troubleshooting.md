# Troubleshooting and verification

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Tooling](https://github.com/wslab-ai/workstar/wiki/Build-Tools-and-Editors) · [Compatibility contract](https://github.com/wslab-ai/workstar/blob/main/docs/compatibility.md)

## A `.workstar` import or prop type fails

Confirm the Vite plugin is installed, or compile with the CLI before running `tsc`. Run the starter's `npm run check` to see generated-module type errors. Use a relative default import for another `.workstar` component, and declare its public props as an exported `Props` interface or type literal. Keep generated TypeScript in the ignored `.workstar/` directory, not inside authored `src/`.

## A markup expression is rejected

Bindings accept a documented path subset, not arbitrary TypeScript. Move calculations into the `<script lang="ts">` block and bind a path. `<Each>` requires a unique stable key; `<Else>` must be nested inside `<If>`. Use `on:event` for native handlers instead of an inline HTML event attribute. Check the file and line in the compiler diagnostic.

## Hydration throws a mismatch

The server and browser must render the same view from the same initial data. Check locale, timestamps, random values, route parameters, and conditional branches. Keep dynamic expressions out of raw-text elements. Do not hide a mismatch by mounting over the server HTML; that replaces the initial DOM and can lose user input.

## A form submits but nothing is delivered

The Node and Worker starter actions intentionally validate and redirect only. Add your own server-side persistence or delivery service. Keep the native `method="post"` form and validate the body in the action. Bound untrusted bodies with `readFormDataWithinLimit`.

## A React or Vue component does not convert

Run `workstar-compile --compat-audit src` and read the first unsupported construct. Source conversion accepts only a limited subset; a passing file may still import a package that requires React or Vue at runtime. The experimental runtime mode covers more React-style source but has different semantics and remains client-rendered. See [migration](https://github.com/wslab-ai/workstar/wiki/Migration) and the [full compatibility guide](https://github.com/wslab-ai/workstar/blob/main/docs/foreign-components.md).

## Verify before shipping

For an application, run its `check` and production `build` scripts, then exercise its actual routes and forms in a browser, including keyboard and no-JavaScript paths where required. For framework changes, `npm run verify` runs formatting, type checks, tests, builds, size checks, package/starter checks, and browser compatibility checks; `npm run bench` prints repeatable local performance measurements. These checks are release gates, not proof that an arbitrary migrated application has full framework parity.
