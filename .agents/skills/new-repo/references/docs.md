# Docs site

Every tool has a docs site on ViteHub Docs at `https://<name>.wordswithagents.com`. Copy `docs/` from whatfrees and rename `whatfrees` everywhere in it. glosslint is the reference for what the pages say.

Tools published before 6 Dec 2026 still serve their docs from `<name>.loadsheet.dev`. Moving each one to `wordswithagents.com` and redirecting the old address is separate work tracked in [issue 6](https://github.com/words-with-agents/.github/issues/6); a new tool starts on `wordswithagents.com`, and this guide changes no DNS or live site.

## The app

- `docs/` is a private workspace package `<name>-docs`. Its Nuxt modules are `vite-hub/nuxt`, `vite-hub/docs/nuxt` and `vite-doctor/nuxt`. It is listed in `pnpm-workspace.yaml`, and the root lint and format leave it out.
- A small inline module copies `.github/assets/logo.svg` and `favicon.svg` into `.generated/public` at build time, so the site and the README show the same files.
- The `docs` block of `nuxt.config.ts` sets:
  - `site` with the name, URL, one-line description and logo;
  - `start` with the header links;
  - `github` with `{ repo: 'words-with-agents/<name>', dir: 'docs/content' }`;
  - `socials` with the npmx package link and `@_onmax on X`;
  - `seoAudit: 'error'`, so a page without a title or description fails the build.
- `vitehub` sets `name: '<name>-docs'`, D1 and KV on Cloudflare (SQLite and memory locally), and `console: true`, so Maxi can leave comments on any page through the ViteHub Console.
- `nitro.cloudflare.wrangler` sets the custom-domain route for `<name>.wordswithagents.com`, `workers_dev: false`, and the Console's public key as a var.
- `dev` runs on a fixed port that no other org repo uses. Run `rg -n 'nuxt dev --port' */docs/package.json` across the org checkouts to see which ports are taken.

## Pages

```txt
content/index.md             the home: ::<name>-hero
content/guide/index.md       what it is and when to use it
content/guide/installation.md
content/guide/agents.md      For agents: what an agent runs, reads and decides
content/guide/<topic>.md     one page per concept a user has to understand
content/reference/cli.md     every command and flag, from --help
content/reference/api.md     every export
```

- **The hero** has four slots: `#agents`, a prompt an agent can paste and follow; `#humans`, the install line; `#code`, one call or command; `#output`, its real output. The agent prompt comes first because agents are the main readers.
- **Page length** follows glosslint's: 250 to 2,300 words, with most pages under 1,000. Split a page that grows past 2,300 words by topic.
- **Leave out a playground, a viewer or a glossary page** unless the task asks for one. Maxi dropped them from readerly's site. glosslint only has them because the glossary is its product.
- **Write the copy with Neon**, the same as the README, then check each flag, default and output against the code. Run `pnpm lint:words`.
- Each page has a `title` and `description` in its frontmatter. Navigation comes from `.navigation.yml` in each folder: `Guide` (`order: 1`) and `Reference` (`order: 2`).

## Deploy

- Cloudflare Workers Builds deploys the site from `main`, with the repo root as the root directory. The build command is `pnpm --filter <name>-docs build`, and the deploy command is `pnpm --filter <name>-docs run deploy`, which applies D1 migrations before uploading the Worker. `docs/README.md` holds these settings: copy it.
- Install the Cloudflare GitHub app on the new repo first. The org's app grant lists repositories one by one, and a missing grant means Workers Builds never sees a push.
- Create the `<name>-docs` D1 database and KV namespace, and put their IDs in `nuxt.config.ts`.
- Link the site in the ViteHub Console. Then `check_app` lists the `comments.*` operations.
- Done when `https://<name>.wordswithagents.com` serves the latest main, the Console shows the app, and `pnpm check:doctor` passes with 0 warnings.
