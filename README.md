<img src="site/logo.svg" alt="" width="72">

# Roomtree website

The source of <https://roomtree-dev.github.io>. Roomtree itself is in
[roomtree-dev/roomtree](https://github.com/roomtree-dev/roomtree).

| Address | Content                                                         |
| ------- | --------------------------------------------------------------- |
| `/`     | the landing page, [`site/index.html`](site/index.html)          |
| `/api/` | the API reference, [`site/api/index.html`](site/api/index.html) |

The API reference reads the OpenAPI documents from the `main` branch of the Roomtree repository. A new
service needs only its name in the list in `site/api/index.html`.

To see the website on your computer, run `pnpm install`, `pnpm build` and
`python3 -m http.server -d dist 3720`. Every push to `main` publishes it.
