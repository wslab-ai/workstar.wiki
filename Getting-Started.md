# Getting started

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Components](https://github.com/wslab-ai/workstar/wiki/Components) · [Deployment](https://github.com/wslab-ai/workstar/wiki/Deployment)

Use Node.js **20 or newer** for the CLI and compiler. The default Vite 8 starter needs Node.js **20.19+ or 22.12+**. The scaffolding command creates a new directory and refuses to overwrite an existing one.

## Choose a starter

| Goal                                      | Template          | Rendering                      | Output                     |
| ----------------------------------------- | ----------------- | ------------------------------ | -------------------------- |
| Client-rendered app on a static host      | `basic` (default) | Browser                        | `dist/`                    |
| Server-rendered app on Node.js            | `node`            | Server; client script optional | Node server plus `public/` |
| Server-rendered app on Cloudflare Workers | `worker`          | Server; client script optional | Worker plus static assets  |

The starter pins matching `workstar`, `workstar-router`, `workstar-app`, and `workstar-compiler` versions where needed. Keep the release set aligned when upgrading.

## Static app

```sh
npx workstar@0.2.1 create my-app
cd my-app
npm install
npm run dev
npm run check
npm run build
```

Edit `src/views/app.workstar`. The `views` directory is a convention, not a required location. `src/main.ts` mounts its exported `render` function into `#app`. Vite compiles `.workstar` imports in memory; `npm run check` writes ignored generated TypeScript to `.workstar/` for type checking. Deploy `dist/` to a static host. This starter has no server rendering or server form handler.

## Node.js SSR

```sh
npx workstar@0.2.1 create my-node-app --template node
cd my-node-app
npm install
npm run check
npm run dev
```

Routes and actions live in `src/app.ts`; `src/server.ts` adapts Node HTTP requests to the standard Fetch `Request`/`Response` contract. For a production build, run `npm run build && npm start`. The example form only validates and redirects; it does not store data or send mail.

## Cloudflare Worker SSR

```sh
npx workstar@0.2.1 create my-worker --template worker
cd my-worker
npm install
npm run check
npm run dev
```

`src/index.ts` defines routes and actions and passes `request` and `env` to `app.fetch`. Pages are server-rendered and their native links and forms work without client JavaScript. `npm run deploy` invokes Wrangler after checking the project; configure your Cloudflare account and deployment settings first. The example contact action validates and redirects without sending mail.

Next: [write a component](https://github.com/wslab-ai/workstar/wiki/Components), then choose [routing](https://github.com/wslab-ai/workstar/wiki/Routing) and [server actions](https://github.com/wslab-ai/workstar/wiki/Pages-and-Forms) if your app needs them.
