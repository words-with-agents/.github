# New repo

Every repository in words-with-agents shares one shape: one npm package at the root, a ViteHub Docs site in `docs/`, Vite+ tooling, uppt releases, and the same README. Follow this guide, and the new repo matches the others from its first commit. You won't have to decide the setup again or fix it in follow-up PRs.

The **reference repos** are the source of truth. Copy their files and rename them. Leave the shared parts as they are:

- **whatfrees**: the repo layout, `package.json`, `vite.config.ts`, `knip.jsonc`, `tsconfig.json`, `pnpm-workspace.yaml`, the docs app, and a CLI that ships an agent skill.
- **fleethosts**: `.github/workflows/` (the only repo with all five workflows and the release title). It is also the reference for a library with no CLI.
- **glosslint**: what the docs say: page kinds and lengths, the hero, and the For agents page.

When this guide and a reference repo disagree, follow this guide and list the difference in your PR. The reference repos drift, and this guide records the decisions.

## Steps

1. **Name and claim.** The name is a short lowercase npm word for what the tool works on, such as `fleethosts` or `whatfrees`. Check that it is free on npm and GitHub. Create `words-with-agents/<name>`, private until the first release unless the task says public. Claim the npm name with the `npm-claim` skill.
   Done when the GitHub repo exists and the npm name is yours.
2. **Scaffold.** Copy the layout and config from whatfrees: [Layout and tooling](#layout-and-tooling).
   Done when `pnpm install` and `pnpm build` pass and the root holds only the files listed there.
3. **Code.** For a CLI, follow [CLI](#cli).
   Done when `npx <name>` with no arguments does the main job, and `pnpm test` passes.
4. **Brand.** Add `.github/assets/logo.svg` and `.github/assets/favicon.svg`. They follow the family logo system: [Logo](#logo).
   Done when both files render at 16 px and 28 px.
5. **README and AGENTS.md.** Follow [README](#readme) and [AGENTS.md](#agentsmd); each ends with its template.
   Done when the README has 600 words or fewer, every link in it resolves, and `pnpm lint:words` passes.
6. **Docs.** Build `docs/` and deploy it to `<name>.wordswithagents.com`: [Docs site](#docs-site).
   Done when the site is live, the Console is linked, and `pnpm check:doctor` passes with 0 warnings.
7. **CI, release and repo settings.** Follow [CI, release and repo settings](#ci-release-and-repo-settings).
   Done when `pnpm ready` passes, CI is green on main, the repo settings match the table in that section, and `0.0.1` is on npm with provenance from the release workflow.
8. **Register it.** Add a T3 Code project with the favicon as its icon, and add the repo to the Words With Agents T3 project. Add one line for the tool to the list in [`profile/README.md`](../profile/README.md), with the README's one-line description.
   Done when the org profile lists the repo and its T3 project shows the logo.

The repo is finished when every step above is done. Report each done-condition with its evidence: the command output, URL or PR.

## Layout and tooling

Copy whatfrees and rename it. This section records the decisions behind it.

### The root

```txt
.agents/glossary.md     product terms, checked by glosslint (lint:words)
.github/assets/         logo.svg, favicon.svg (and banner.svg if the README uses one)
.github/workflows/      ci.yml, pkg-pr-new.yml, pr-title.yml, pullfrog.yml, release.yaml
docs/                   the ViteHub Docs site, a private workspace package <name>-docs
src/                    TypeScript, one module per concern; src/cli.ts is the bin entry
test/                   Vitest through `vp test`
skills/<name>/SKILL.md  only for a CLI that agents run (see CLI)
.gitignore .node-version AGENTS.md LICENSE README.md
doctor.config.json knip.jsonc package.json pnpm-lock.yaml pnpm-workspace.yaml tsconfig.json vite.config.ts
```

- **No `scripts/` folder.** Maxi asked for clean repos, without a `scripts/` folder, and every repo in the org follows that rule. A task that needs a script becomes a `package.json` script that calls a tool or a CLI subcommand. If it has to be code, it goes in `src/` with a test.
- Add `SPEC.md`, `DESIGN.md`, `NOTICE`, `examples/`, `bench/` or `eval/` only when the repo needs one: a spec agents work from, a design system the docs use, third-party data you redistribute, or runnable examples the docs link to.
- Use one package at the root. Use a monorepo (`packages/*`, `apps/*`) only when the repo publishes more than one package, as loadsheet does. One package keeps the README, the docs and the release one-to-one with what people install.

### package.json

- `"type": "module"`, ESM only, `"sideEffects": false`, and `exports` with `types` and `default` for each subpath, plus `./package.json`.
- `"files": ["dist"]`. Add `"skills"` when the package ships an agent skill.
- `"bin": { "<name>": "./dist/cli.mjs" }` for a CLI.
- `"homepage": "https://<name>.wordswithagents.com"`, `"author": "onmax"`, `"license": "MIT"`, and `repository` and `bugs` pointing at `words-with-agents/<name>`.
- `LICENSE` is MIT with `Copyright (c) <year> onmax`, the same holder as `author`.
- `"publishConfig": { "access": "public", "provenance": true }`. Provenance links each version on npm to the CI run that built it.
- `"engines": { "node": ">=22.20.0" }` and `"packageManager": "pnpm@<the version the other repos pin>"`. `.node-version` names the Node that CI and local runs use.
- The scripts, with these names, because CI, the Babysitter and agents call them by name:

| Script                | Runs                                                                                |
| --------------------- | ----------------------------------------------------------------------------------- |
| `build`               | `vp pack`                                                                           |
| `lint`, `fmt`, `test` | `vp lint`, `vp fmt`, `vp test`                                                      |
| `typecheck`           | `tsrs --noEmit`                                                                     |
| `lint:words`          | `glosslint check README.md docs/content`                                            |
| `check`               | `vp check && pnpm typecheck && pnpm lint:words`                                     |
| `check:doctor`        | `vite-doctor . --strict --max-warnings 0 --config doctor.config.json`               |
| `knip`                | `knip && knip --production --include exports,types,files --workspace .`             |
| `ready`               | `vp fmt && pnpm build && pnpm check && pnpm check:doctor && pnpm knip && pnpm test` |
| `prepare`             | `vp config`                                                                         |

`pnpm ready` is the gate: run it before every push.

### Tooling decisions

- **Vite+ (`vp`)** builds, lints, formats and tests. `vp pack` builds instead of a separate `tsdown.config.ts`: the `pack` block in `vite.config.ts` holds one entry per export and the bin, with `dts`, `fixedExtension` and `publint: true`.
- **Lint** bans `any` in `src/` (`typescript/no-explicit-any: "error"`) and runs type-aware. `docs/` is left out of `vp fmt` and `vp lint`, because Nuxt and Vite Doctor check it.
- **knip** marks production entries and `src` patterns with `!`. Without them, `knip --production` checks no files and still passes.
- **pnpm-workspace.yaml** lists `.` and `docs`, uses `catalogMode: prefer` with every dependency version in `catalog:`, and adds `minimumReleaseAgeExclude` only for packages the org or ViteHub publishes, each with a comment saying why.
- **tsconfig.json** is strict with `noUncheckedIndexedAccess`, `module: nodenext`, `allowImportingTsExtensions` and `erasableSyntaxOnly`, so source imports `./x.ts` and runs on Node without a build.
- **vite-doctor** checks `src/` and the docs app. Any suppression in `doctor.config.json` carries a `reason`. Add `--baseline doctor-baseline.json --new-only` only when you adopt an existing codebase. A new repo starts at zero.

## CLI

Most org tools are read by coding agents as often as by people, so every CLI follows readerly's model: it detects the reader and shapes the output for that reader. whatfrees is the reference; copy `src/cli.ts` and `src/main.ts`.

- **Output goes through readerly.** Use `createOut`, `readerFlags` and `FailureError`/`failure` for every line the command prints. The only exception is `--version` in `src/cli.ts`. readerly decides whether a person, an agent, CI or a program asking for `--json` is reading. It also caps the output for agents, with a `hidden:` footer and `--full`, so a long report does not flood the agent's context. Maxi asked for "the philosophy of readerly" in every CLI: [readerly.loadsheet.dev/guide/agents](https://readerly.loadsheet.dev/guide/agents).
- **Arguments go through `node:util` `parseArgs`.** It is built into Node, adds no dependency, and is what fleetrc, is-mcp-ok, loadsheet and whatfrees use. Wire it to readerly as in [Wire your argument parser](https://readerly.loadsheet.dev/guide/installation#wire-your-argument-parser).
- **The bare command does the main job.** `npx <name>` with no arguments runs what most people came for, as `npx whatfrees` does. Add a subcommand only for a second job that takes different input, such as `whatfrees check <path>`. Maxi questioned is-mcp-ok's `mcp` subcommand because it added a word and did no job of its own.
- **`src/cli.ts` stays tiny.** It answers `--version` from `package.json`, then imports `./main.ts` lazily. This keeps `--version` fast and lets tests import `main(argv)` and check its exit code without spawning a process.
- **`--json` prints a versioned document**, `"schema": "<name>/<thing>@1"`, exported from `<name>/schema`. Agents and tests rely on that shape, so a breaking change bumps the version.
- **Exit codes are readerly's:** 0 ok, 1 failed, 2 change the invocation, 3 and up the tool's own. The table is in [Exit codes](https://readerly.loadsheet.dev/guide/failures#exit-codes). Code 2 tells an agent that rerunning the same command gives the same result.
- **Usage text** is a plain template string in `main.ts`: one line on what the tool does, then the usage lines, then the options. It is what `--help` prints and what the docs' CLI reference copies.
- **Ship a skill when agents run the CLI.** Put it at `skills/<name>/SKILL.md` in the Agent Skills format, add `"skills"` to `files`, and link it from the README's For agents section. Its description lists the situations that call for the tool, such as "the disk is full", so an agent finds it without knowing the tool's name.

A library without a CLI, like readerly, skillrc or fleethosts, skips this section. Its README says which package is its CLI, if one exists.

## README

Start from the template at the end of this section. Its order is fixed, so a reader who knows one org README can find their way in any other:

1. **Title.** The logo beside the name: `<h1><img src=".github/assets/logo.svg" alt="" height="28"> <name></h1>`. Maxi asked for the logo in every README and docs site. fleethosts, skillrc and is-mcp-ok use this form. Maxi chose this form for every repo on 6 Dec 2026 (Q-636), so repos with a banner or a wordmark move to it.
2. **Badges**, inside `<!-- automd:comark-badges packages=<name> -->`: npm version, monthly downloads, CI on `pkg-pr-new.yml`, and the MIT license. On the next line, outside the automd block, a docs badge with the domain as its value.
3. **One paragraph** naming the reader's problem and what the tool does about it. Write it as an outcome ("Tells a coding agent what deleting each thing on the disk really frees"), with no feature list. Maxi's README requests start from the user's problem and how the tool solves it.
4. **A link row**: `[Docs] · [Installation] · …the main guide pages… · [For agents]`. Every link points at the docs site, never at `docs/content/*.md` on GitHub.
5. **`## Install`**: `npx <name>` for a CLI, then `npm install <name>`, then one line on the Node version and platforms.
6. **`## Use`**: one real example and its real output, copied from a run. Maxi rejects examples that are hard to follow, so pick the shortest one that shows the main job.
7. **`## For agents`**: what an agent should run or read. That can be the shipped skill, a prompt to paste, or the For agents page.
8. **`## License`**: `MIT`, plus a `NOTICE` pointer when the package bundles third-party data.

Rules:

- **600 words or fewer, with no docs section.** The README sells the tool and gets it running. The docs site explains it. Maxi called long READMEs too long more than once, and every org README was cut to this limit.
- **Write the copy with Neon** (Gemini Neon in Antigravity or T3 Code) from a brief with the facts, then check every name, flag and number against the code. Maxi asks for Neon's voice for README and docs copy.
- **Every word passes `pnpm lint:words`.** A new product term goes into `.agents/glossary.md` first.
- **Commands and output are real.** Paste them from a run of the published package, not from memory.

### README template

````markdown
<h1><img src=".github/assets/logo.svg" alt="" height="28"> <name></h1>

<!-- automd:comark-badges packages=<name> -->

[![npm version](https://comark-ui.onmax.me/badge.svg?source=npm-version&package=<name>&label=<name>&icon=npm)](https://www.npmjs.com/package/<name>)
[![npm downloads](https://comark-ui.onmax.me/badge.svg?source=npm-downloads&package=<name>&period=month&icon=npm)](https://www.npmjs.com/package/<name>)
[![CI](https://comark-ui.onmax.me/badge.svg?source=github-actions&repository=words-with-agents%2F<name>&workflow=pkg-pr-new.yml&icon=github)](https://github.com/words-with-agents/<name>/actions/workflows/pkg-pr-new.yml)
[![license: MIT](https://comark-ui.onmax.me/badge.svg?label=license&value=MIT)](./LICENSE)

<!-- /automd -->

[![docs](https://comark-ui.onmax.me/badge.svg?label=docs&value=<name>.wordswithagents.com)](https://<name>.wordswithagents.com)

<One paragraph: the reader's problem, and what <name> does about it.>

[Docs](https://<name>.wordswithagents.com) · [Installation](https://<name>.wordswithagents.com/guide/installation) · <[Main page](https://<name>.wordswithagents.com/guide/<page>)> · [For agents](https://<name>.wordswithagents.com/guide/agents)

## Install

```sh
npx <name>
```

```sh
npm install <name>
```

Node.js 22.20 or later<, on Linux or macOS>.

## Use

<The shortest real example that shows the main job, then its real output.>

```sh
npx <name>
```

```txt
<output pasted from a run>
```

## For agents

<What an agent runs or reads: the skill in `skills/<name>/SKILL.md`, a prompt to paste into `AGENTS.md`, or the For agents page.>

## License

MIT
````

## Logo

- `.github/assets/logo.svg` and `.github/assets/favicon.svg`. The docs site copies both from there at build time, and the T3 Code project uses the favicon, so the README, the site and T3 Code always show the same mark.
- Use the shape fleethosts, skillrc and whatfrees share: a `viewBox="0 0 32 32"`, flat paths with no gradients or shadows, an ink class `.i` (`#1c1c1a`, dark `#ececea`) and at most one accent block `.a`, and a `<title>` with the name. The dark colors come from `@media (prefers-color-scheme: dark)` inside the SVG, so one file works on GitHub, npm and the docs in both themes.
- **Each tool has its own accent color**, one no other tool uses, so the marks tell apart in a row of favicons. Cobalt is the org's color, so no tool uses it.
- The mark shows what the tool works on (hosts as a row of hulls, skills as a sail, freed space as an opened ring) and contains no letters. It has to read at 16 px.
- Make three options as prototypes and let Maxi pick one before committing.

## AGENTS.md

Start from the template at the end of this section. Every org repo uses the same four parts:

- **Rules**: the invariants a change must keep, each with its reason.
- **Easy to break**: the traps in this code a newcomer would hit, each with where it lives.
- **Quick checks**: a table of "when you change X, run Y", using the `package.json` script names.
- **Conventions**: the shared bullets from the template, plus the repo's own.

Keep it to what the code, the config and `--help` can't tell an agent: the reasons, the traps and the unwritten conventions. Point to `.agents/glossary.md` for product terms.

### AGENTS.md template

````markdown
# <name>

<What the package does and for whom, in two or three sentences. Name each entry and the file it starts from. `docs/` is the docs site (<name>.wordswithagents.com), a separate Nuxt app on ViteHub Docs.>

## Rules

- <An invariant a change must keep, and why. Name the test that fails when it breaks.>
- Exported names and signatures stay stable; a change to one is a breaking change.
- `docs/` is a separate Nuxt app with its own style. The root lint and format skip it; its build and Vite Doctor check it.

## Easy to break

- The public API is the entries in `vite.config.ts` (`pack.entry`). A new subpath needs an entry there and an `exports` entry in `package.json`.
- The docs pages (`docs/content`) quote flags, defaults and fields from `src/`. A change to one changes those pages, and `pnpm lint:words` checks their wording.
- <A trap specific to this code, and where it lives.>

## Quick checks

| Change                        | Command                               |
| ----------------------------- | ------------------------------------- |
| One module                    | `pnpm test run test/<module>.test.ts` |
| Lint and format changed files | `vp check --fix <files>`              |
| Lint, format, types and words | `pnpm check`                          |
| Unused files and exports      | `pnpm knip`                           |
| Everything before a PR        | `pnpm ready`                          |
| Docs site                     | `pnpm --filter <name>-docs build`     |
| Vite Doctor, strict           | `pnpm check:doctor`                   |

## Conventions

- Comments say why, never what.
- A `catch` that swallows an error says why in one line.
- A fallback needs a caller that produces that input.
- If a change contradicts a statement in a doc, fix that statement in the same commit. Docs describe the current state.
- Product terms live in `.agents/glossary.md`; use its words in code, docs and messages.
- PR titles are conventional commits (`type(scope): summary`, lowercase after the colon), because the squash merge lands the title on main and uppt builds the changelog from it.
````

## Docs site

Every tool has a docs site on ViteHub Docs at `https://<name>.wordswithagents.com`. Copy `docs/` from whatfrees and rename `whatfrees` everywhere in it. glosslint is the reference for what the pages say.

Tools published before 6 Dec 2026 still serve their docs from `<name>.loadsheet.dev`. Moving each one to `wordswithagents.com` and redirecting the old address is separate work tracked in [issue 6](https://github.com/words-with-agents/.github/issues/6); a new tool starts on `wordswithagents.com`, and this guide changes no DNS or live site.

### The app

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

### Pages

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

### Deploy

- Cloudflare Workers Builds deploys the site from `main`, with the repo root as the root directory. The build command is `pnpm --filter <name>-docs build`, and the deploy command is `pnpm --filter <name>-docs run deploy`, which applies D1 migrations before uploading the Worker. `docs/README.md` holds these settings: copy it.
- Install the Cloudflare GitHub app on the new repo first. The org's app grant lists repositories one by one, and a missing grant means Workers Builds never sees a push.
- Create the `<name>-docs` D1 database and KV namespace, and put their IDs in `nuxt.config.ts`.
- Link the site in the ViteHub Console. Then `check_app` lists the `comments.*` operations.
- Done when `https://<name>.wordswithagents.com` serves the latest main, the Console shows the app, and `pnpm check:doctor` passes with 0 warnings.

## CI, release and repo settings

Copy `.github/workflows/` from fleethosts. Every action is pinned to a commit SHA, with its version in a comment. Keep the SHAs as they are, because the copied files are already reviewed and pinned.

### Workflows

| File             | What it does                                                                                                                                                                                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ci.yml`         | `pnpm install`, build, `pnpm check`, `pnpm check:doctor` and the tests, plus the tests again on the lowest Node in `engines`. It uploads `dist`, and the release workflow calls it to verify a tag. Add a `pnpm knip` step as whatfrees has; fleethosts's copy lacks it. |
| `pkg-pr-new.yml` | Publishes every PR as an installable preview on pkg.pr.new. The README's CI badge points at it.                                                                                                                                                                          |
| `pr-title.yml`   | Fails a PR whose title is not a conventional commit, except uppt's own `release/v*` PRs. A squash merge lands the title on main, and uppt builds the changelog and the version bump from those titles.                                                                   |
| `pullfrog.yml`   | The Pullfrog review agent on PRs.                                                                                                                                                                                                                                        |
| `release.yaml`   | uppt: keeps a release PR open, tags and creates the GitHub release when it merges, then publishes to npm.                                                                                                                                                                |

### Releases

- **uppt** (`danielroe/uppt`, the same pinned version in every repo) runs the release. Leave `version` in `package.json` alone. Merging uppt's release PR is the release, and its title is `chore(release): v{version}`, so it passes `pr-title.yml` too.
- **npm publishes through trusted publishing** (OIDC) from the `publish` job in the `npm` environment, with `npm publish --provenance`. No npm token is stored anywhere. Then the job reads the version back from the registry.
- **The first release is `0.0.1`.** An OIDC release can't create a new npm name, so first claim it with the `npm-claim` skill. That publishes a `0.0.0` placeholder and sets the trusted publisher to `words-with-agents/<name>`, workflow `release.yaml`, environment `npm`. Each registry write needs Maxi's security key. Then merge uppt's first release PR. Any other npm change goes through the `npm-write` skill.
- Make the repo public before the first real release, because provenance and the README badges need a public repo.

### Repo settings

| Setting                 | Value                                                     | Why                                                                     |
| ----------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------- |
| Merge button            | Squash only; merge commits and rebase off                 | One commit per PR on main, titled by the PR                             |
| Squash commit title     | `PR_TITLE`                                                | The conventional PR title lands on main even when the PR has one commit |
| Delete branch on merge  | On                                                        |                                                                         |
| Environment             | `npm`                                                     | The trusted publisher is bound to it                                    |
| GitHub apps             | Pullfrog, the Babysitter, Cloudflare Workers Builds       | Review, merging when checks pass, and the docs deploy                   |
| Topics                  | 5 to 15 words people search for                           | npm and GitHub search                                                   |
| Description and website | The README's one line, and `https://<name>.wordswithagents.com` |                                                                         |

Set them with `gh api -X PATCH repos/words-with-agents/<name> -f squash_merge_commit_title=PR_TITLE -F allow_merge_commit=false -F allow_rebase_merge=false -F delete_branch_on_merge=true`, then check with `gh api repos/words-with-agents/<name> --jq '{allow_squash_merge, allow_merge_commit, allow_rebase_merge, delete_branch_on_merge, squash_merge_commit_title}'`.

Commits and PR titles follow conventional commits: `type(scope): summary`, lowercase after the colon, with `feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `build`, `ci` or `chore`.
