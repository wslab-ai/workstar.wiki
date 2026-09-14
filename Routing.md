# Routing

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Pages and forms](https://github.com/wslab-ai/workstar/wiki/Pages-and-Forms)

`workstar-router` matches **pathnames** and builds links on both server and browser. It has no DOM dependency and does not intercept navigation. Native `<a href>` links remain the default.

```ts
import { createRouter } from "workstar-router";

const router = createRouter([
  {
    name: "home",
    path: "/:locale?",
    validate: {
      locale: (value) => ["en", "de"].includes(value),
    },
  },
  { name: "service", path: "/:locale?/services/:service" },
] as const);

const match = router.match("/de/services/audit");
// { name: 'service', path: '/:locale?/services/:service',
//   params: { locale: 'de', service: 'audit' } }

const href = router.href("service", { locale: "de", service: "audit" });
// '/de/services/audit'
```

Patterns use static segments (`/about`), required parameters (`:id`), optional parameters (`:locale?`), and a final rest parameter (`*path`). Static segments outrank parameters. `match` returns `null` for an unmatched or unsafe pathname. Parameters are decoded when matching and encoded when generating an `href`; `validate` can constrain a parameter, such as a supported locale. Pass a pathname like `new URL(request.url).pathname`, not a full URL with query string.

`router.href` throws for unknown routes, missing required parameters, unexpected parameters, and invalid values. The `createApp` result exposes its router as `app.router`, so server page handlers and link generation can share the same route manifest. URL matching does not provide client-side transitions, loaders, or form processing; [workstar-app](https://github.com/wslab-ai/workstar/wiki/Pages-and-Forms) handles HTTP pages and actions.
