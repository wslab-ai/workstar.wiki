# Deployment

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Getting started](https://github.com/wslab-ai/workstar/wiki/Getting-Started) · [Pages and forms](https://github.com/wslab-ai/workstar/wiki/Pages-and-Forms)

Choose a host based on the rendering your pages need. Static output is enough for a client-rendered app. Public content that must be available in initial HTML needs a server-rendered route or a separate prerender step. The starters do not silently add prerendering, authentication, data storage, or delivery services.

## Static hosting

The default starter's `npm run build` produces `dist/`. Serve that directory with a static host. Configure the host's fallback rule if your own client-side route scheme needs one; Workstar's optional router does not intercept links or provide such a scheme. Check the built page with JavaScript disabled when SEO or no-JavaScript behavior matters—the static starter is client-rendered.

## Node.js

The Node starter runs `npm run build && npm start`. Its server listens on `127.0.0.1:3000` by default; set `HOST` and `PORT` for the deployment environment. Keep `public/` alongside compiled `dist/` so the CSS asset paths resolve. The included adapter converts Node HTTP streams and headers to Fetch `Request`/`Response`, while `workstar-app` owns page and action dispatch.

## Cloudflare Workers

The Worker starter runs `npm run check` and then `npm run deploy` with Wrangler. Its configured static assets serve CSS; the Worker handles pages and POST actions through `app.fetch(request, env)`. Review `wrangler.jsonc`, bind required services and secrets in your own application, and verify asset paths and routes after deployment. The included form is a validation example, not a mail service.

On either server, add an explicit client script only for interactions that need hydration. Server-rendered native links and forms work without one. When hydrating, create the same initial view on client and server and check for mismatches in a production build. See [rendering](https://github.com/wslab-ai/workstar/wiki/Rendering-and-Hydration) for the hydration contract.
