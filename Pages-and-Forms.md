# Pages and forms

[Wiki home](https://github.com/wslab-ai/workstar/wiki/Home) · [Routing](https://github.com/wslab-ai/workstar/wiki/Routing) · [Deployment](https://github.com/wslab-ai/workstar/wiki/Deployment)

`workstar-app` combines the router with server rendering behind a Fetch-native `app.fetch(request, env)` contract. A route can define `page` for GET/HEAD and `action` for POST. The platform adapter supplies standard `Request` and receives `Response`.

```ts
import { html } from "workstar";
import {
  createApp,
  FormBodyError,
  readFormDataWithinLimit,
  redirect,
} from "workstar-app";

const app = createApp({
  routes: [
    {
      name: "home",
      path: "/",
      page: () => ({
        lang: "en",
        title: "Home",
        description: "A Workstar page",
        content: html`<main>
          <h1>Welcome</h1>
          <form method="post" action="/contact">
            <label>Name <input name="name" required /></label>
            <button type="submit">Send</button>
          </form>
        </main>`,
      }),
    },
    {
      name: "contact",
      path: "/contact",
      action: async ({ request }) => {
        let form: FormData;
        try {
          form = await readFormDataWithinLimit(request, 8 * 1024);
        } catch (error) {
          if (error instanceof FormBodyError)
            return new Response(error.message, { status: error.status });
          throw error;
        }
        const name = form.get("name");
        if (typeof name !== "string" || !name.trim())
          return new Response("Name is required", { status: 400 });
        // Persist or send data here before redirecting.
        return redirect("/");
      },
    },
  ],
});
```

For user-supplied form bodies, use `readFormDataWithinLimit(request, maxBytes)` to bound memory; catch `FormBodyError` and return its `status`. The [Worker starter action](https://github.com/wslab-ai/workstar/blob/main/templates/worker/src/index.ts) shows validation and a redirect. It deliberately does not send mail. `redirect()` defaults to HTTP 303, which sends a successful POST back to a GET page.

A page returns `lang`, `title`, and `content`, with optional `description`, `stylesheets`, `scripts`, `head`, `status`, and `headers`. `head` supports metadata, links, scripts, and JSON-LD through typed entries. Assets and link URLs in the document must use HTTP(S) or relative URLs; dynamic HTML text and attributes are escaped. `renderDocument(page)` is available if you want the document renderer without `createApp`.

`createApp` also accepts `notFound` and `onError` handlers. An unmatched route returns 404; an unsupported method returns 405 with `Allow`. The server layer does not provide authentication, storage, uploads, asset serving, or deployment wiring. Add those in the application or platform adapter. Omit `scripts` for a page that needs no client JavaScript; native links and HTML forms remain usable.
