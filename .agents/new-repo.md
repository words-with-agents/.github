# New repo

Every repository in words-with-agents shares one shape: one npm package at the root, a ViteHub Docs site in `docs/`, Vite+ tooling, uppt releases, and the same README.

The **reference repos** are the source of truth. Copy their files from GitHub `main` (a local checkout can be months old) and rename them:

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
   Done when `pnpm ready` passes, CI is green on main, the repo settings match the table in that section, and the first version is on npm with provenance from the release workflow.
8. **Register it.** Add a T3 Code project with the favicon as its icon, and add the repo to the Words With Agents T3 project. Add one line for the tool to the list in [`profile/README.md`](../profile/README.md), with the README's one-line description.
   Done when the org profile lists the repo and its T3 project shows the logo.

The repo is finished when every step above is done. Report each done-condition with its evidence: the command output, URL or PR.

## Layout and tooling

```txt
.agents/glossary.md     product terms, checked by glosslint (lint:words)
.github/assets/         logo.svg, favicon.svg
.github/workflows/      ci.yml, pkg-pr-new.yml, pr-title.yml, pullfrog.yml, release.yaml
docs/                   the ViteHub Docs site, a private workspace package <name>-docs
src/                    TypeScript, one module per concern; src/cli.ts is the bin entry
test/                   Vitest through `vp test`
skills/<name>/SKILL.md  only for a CLI that agents run (see CLI)
.gitignore .node-version AGENTS.md LICENSE README.md
doctor.config.json knip.jsonc package.json pnpm-lock.yaml pnpm-workspace.yaml tsconfig.json vite.config.ts
```

- **No `scripts/` folder.** A task that needs a script becomes a `package.json` script that calls a tool or a CLI subcommand. If it has to be code, it goes in `src/` with a test.
- Add `SPEC.md`, `NOTICE`, `examples/`, `bench/` or `eval/` only when the task needs one.
- Use one package at the root. Use a monorepo (`packages/*`, `apps/*`) only when the repo publishes more than one package, as loadsheet does.
- `homepage` is `https://<name>.wordswithagents.com`; whatfrees still says loadsheet.dev.
- `LICENSE` is MIT with `Copyright (c) <year> onmax`, the same holder as `author`; whatfrees still says Words With Agents.
- Keep whatfrees's script names, because CI, the Babysitter and agents call them by name. Drop `bench`, `eval` and the `--baseline … --new-only` flags of `check:doctor`: a new repo starts at zero. `pnpm ready` is the gate before every push.
- **knip** marks production entries and `src` patterns with `!`. Without them, `knip --production` checks no files and still passes.

## CLI

Most org tools are read by coding agents as often as by people, so every CLI follows readerly's model. Copy `src/cli.ts` and `src/main.ts` from whatfrees.

- **Output goes through readerly** (`createOut`, `readerFlags`, `failure`) for every line except `--version`. Maxi asked for "the philosophy of readerly" in every CLI: [readerly.loadsheet.dev/guide/agents](https://readerly.loadsheet.dev/guide/agents).
- **Arguments go through `node:util` `parseArgs`**, which adds no dependency. Wire it as in [Wire your argument parser](https://readerly.loadsheet.dev/guide/installation#wire-your-argument-parser).
- **The bare command does the main job.** `npx <name>` with no arguments runs what most people came for, as `npx whatfrees` does. Add a subcommand only for a second job that takes different input, such as `whatfrees check <path>`. Maxi questioned is-mcp-ok's `mcp` subcommand because it added a word and did no job of its own.
- **`--json` prints a versioned document**, `"schema": "<name>/<thing>@1"`, exported from `<name>/schema`. A breaking change bumps the version.
- **Ship a skill when agents run the CLI**, at `skills/<name>/SKILL.md`, linked from the README's For agents section. Its description lists the situations that call for the tool, such as "the disk is full", so an agent finds it without knowing the tool's name.

A library without a CLI, like readerly, skillrc or fleethosts, skips this section.

## README

Start from the template below. Three things in it are easy to get wrong:

- **The title** is the logo beside the name: `<h1><img src=".github/assets/logo.svg" alt="" height="28"> <name></h1>`. Maxi chose this form for every repo on 6 Dec 2026 (Q-636), so repos with a banner or a wordmark, such as whatfrees, are not the model.
- **The paragraph** names the reader's problem and what the tool does about it, as an outcome ("Tells a coding agent what deleting each thing on the disk really frees"), with no feature list.
- **Every link** points at the docs site, never at `docs/content/*.md` on GitHub.

Rules:

- **600 words or fewer, with no docs section.** The README sells the tool and gets it running. The docs site explains it. Maxi called long READMEs too long more than once.
- **Write the copy with Neon** (Gemini Neon in Antigravity or T3 Code) from a brief with the facts, then check every name, flag and number against the code. Maxi asks for Neon's voice for README and docs copy.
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

- `.github/assets/logo.svg` and `.github/assets/favicon.svg`. The docs site and the T3 Code project reuse both files.
- Start from fleethosts's `logo.svg`: keep the `viewBox`, the `.i` and `.a` classes and the dark media query; change the paths and the accent.
- **Each tool has its own accent color**, one no other tool uses, so the marks tell apart in a row of favicons. Cobalt is the org's color, so no tool uses it.
- The mark shows what the tool works on (hosts as a row of hulls, skills as a sail, freed space as an opened ring) and contains no letters. It has to read at 16 px.
- Make three options as prototypes and let Maxi pick one before committing.

## AGENTS.md

Start from the template below. Keep it to what the code, the config and `--help` can't tell an agent: the reasons, the traps and the unwritten conventions. Point to `.agents/glossary.md` for product terms.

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

The reference repos still serve their docs from `<name>.loadsheet.dev` ([issue 6](https://github.com/words-with-agents/.github/issues/6)). A new tool uses `wordswithagents.com`, and this guide changes no DNS or live site.

- After renaming, replace what is whatfrees's own in `nuxt.config.ts`: `site.url` and the wrangler route, the D1 and KV IDs, the Console key var, `start.links`, and the dev port.
- `dev` runs on a fixed port that no other org repo uses. Run `rg -n 'nuxt dev --port' */docs/package.json` across the org checkouts to see which ports are taken.
- **Page length** follows glosslint's: 250 to 2,300 words, with most pages under 1,000. Split a page that grows past 2,300 words by topic.
- **Leave out a playground, a viewer or a glossary page** unless the task asks for one. Maxi dropped them from readerly's site.
- **Write the copy with Neon**, the same as the README, then check each flag, default and output against the code.

Deploy:

- Install the Cloudflare GitHub app on the new repo first. The org's app grant lists repositories one by one, and a missing grant means Workers Builds never sees a push.
- Create the `<name>-docs` D1 database and KV namespace, and put their IDs in `nuxt.config.ts`.
- Link the site in the ViteHub Console. Then `check_app` lists the `comments.*` operations.

## CI, release and repo settings

Copy all five workflows in `.github/workflows/` from fleethosts, with their action SHAs untouched, and add whatfrees's `pnpm knip` step to `ci.yml`.

- Leave `version` in `package.json` alone. Merging uppt's release PR is the release, and its title `chore(release): v{version}` passes `pr-title.yml`.
- **The first release.** An OIDC release can't create a new npm name, so first claim it with the `npm-claim` skill. That publishes a `0.0.0` placeholder and sets the trusted publisher to `words-with-agents/<name>`, workflow `release.yaml`, environment `npm`. Each registry write needs Maxi's security key. Then merge uppt's first release PR; uppt picks the version from the commit types. Any other npm change goes through the `npm-write` skill.
- Make the repo public before the first real release, because provenance and the README badges need a public repo.

| Setting                 | Value                                                     | Why                                                                     |
| ----------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------- |
| Merge button            | Squash only; merge commits and rebase off                 | One commit per PR on main, titled by the PR                             |
| Squash commit title     | `PR_TITLE`                                                | The conventional PR title lands on main even when the PR has one commit |
| Delete branch on merge  | On                                                        |                                                                         |
| Environment             | `npm`                                                     | The trusted publisher is bound to it                                    |
| GitHub apps             | Pullfrog, the Babysitter, Cloudflare Workers Builds       | Review, merging when checks pass, and the docs deploy                   |
| Topics                  | 5 to 15 words people search for                           | npm and GitHub search                                                   |
| Description and website | The README's one line, and `https://<name>.wordswithagents.com` |                                                                         |

Most reference repos still have the wrong squash title, so set these with `gh api -X PATCH repos/words-with-agents/<name> -f squash_merge_commit_title=PR_TITLE -F allow_merge_commit=false -F allow_rebase_merge=false -F delete_branch_on_merge=true`.
