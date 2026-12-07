# Hold That Thought

A quiz about the stories we tell about the people we love. Same moment, four stories, one of them is a question.

- `public/index.html` is the whole site: scenarios, quiz logic and styling in one file.
- `wrangler.jsonc` serves `public/` as static assets on the Cloudflare Worker named `askfirst`.

Deploy with `npx wrangler deploy`, or let Cloudflare Workers Builds deploy on push to `main`.
