# API reference

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Reactivity](https://github.com/wslab-ai/workstar/wiki/Reactivity) · [Rendering](https://github.com/wslab-ai/workstar/wiki/Rendering-and-Hydration)

This map covers public entry points in the 0.2.1 release set. TypeScript declarations in the installed package define exact overloads and types.

| Import                     | Public API                                                                            | Purpose                                                |
| -------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `workstar`                 | `signal`, `computed`, `effect`, `tick`, `store`                                       | Reactive state and scheduling                          |
| `workstar`                 | `html`, `attr`, `attrs`, `on`, `elementRef`, `textareaValue`, `repeat`                | Templates and directives                               |
| `workstar`                 | `mount`, `hydrate`                                                                    | Browser rendering and hydration; both return disposers |
| `workstar` types           | `Readable`, `Writable`, `Template`                                                    | State and template contracts                           |
| `workstar/server`          | `renderToString`                                                                      | Escaped HTML with hydration markers                    |
| `workstar-router`          | `createRouter`                                                                        | URL matching and link generation                       |
| `workstar-app`             | `createApp`, `renderDocument`, `redirect`, `readFormDataWithinLimit`, `FormBodyError` | Fetch-native pages, documents, and actions             |
| `workstar-app` types       | `RequestContext`, `AppRoute`, `AppOptions`, `PageDocument`, `HeadEntry`               | Server contracts                                       |
| `workstar-compiler/vite`   | `workstar`                                                                            | Optional Vite build plugin                             |
| `workstar-compiler/compat` | `convertReactComponent`, `convertVueComponent`                                        | Source-conversion integration                          |

`workstar/dev` exports development update helpers used by the static starter. `workstar/compat/react`, its JSX/client subpaths, and `workstar/compat/react-router` are experimental runtime-compatibility entry points; follow the [migration guide](https://github.com/wslab-ai/workstar/wiki/Migration) rather than treating them as a complete React API. The compiler CLI binary is `workstar-compile`; the project scaffolder binary is `workstar`.

For concrete contracts, see the [core exports](https://github.com/wslab-ai/workstar/blob/main/src/index.ts), [router exports](https://github.com/wslab-ai/workstar/blob/main/packages/router/src/index.ts), [app exports](https://github.com/wslab-ai/workstar/blob/main/packages/app/src/index.ts), and [compiler package](https://github.com/wslab-ai/workstar/blob/main/packages/compiler/README.md).
