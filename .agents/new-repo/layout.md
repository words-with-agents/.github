# Layout and tooling

Copy whatfrees and rename it. This file records the decisions behind it.

## The root

```txt
.agents/glossary.md     product terms, checked by glosslint (lint:words)
.github/assets/         logo.svg, favicon.svg (and banner.svg if the README uses one)
.github/workflows/      ci.yml, pkg-pr-new.yml, pr-title.yml, pullfrog.yml, release.yaml
docs/                   the ViteHub Docs site, a private workspace package <name>-docs
src/                    TypeScript, one module per concern; src/cli.ts is the bin entry
test/                   Vitest through `vp test`
skills/<name>/SKILL.md  only for a CLI that agents run (see cli.md)
.gitignore .node-version AGENTS.md LICENSE README.md
doctor.config.json knip.jsonc package.json pnpm-lock.yaml pnpm-workspace.yaml tsconfig.json vite.config.ts
```

- **No `scripts/` folder.** Maxi asked for clean repos, without a `scripts/` folder, and every repo in the org follows that rule. A task that needs a script becomes a `package.json` script that calls a tool or a CLI subcommand. If it has to be code, it goes in `src/` with a test.
- Add `SPEC.md`, `DESIGN.md`, `NOTICE`, `examples/`, `bench/` or `eval/` only when the repo needs one: a spec agents work from, a design system the docs use, third-party data you redistribute, or runnable examples the docs link to.
- Use one package at the root. Use a monorepo (`packages/*`, `apps/*`) only when the repo publishes more than one package, as loadsheet does. One package keeps the README, the docs and the release one-to-one with what people install.

## package.json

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

## Tooling decisions

- **Vite+ (`vp`)** builds, lints, formats and tests. `vp pack` builds instead of a separate `tsdown.config.ts`: the `pack` block in `vite.config.ts` holds one entry per export and the bin, with `dts`, `fixedExtension` and `publint: true`.
- **Lint** bans `any` in `src/` (`typescript/no-explicit-any: "error"`) and runs type-aware. `docs/` is left out of `vp fmt` and `vp lint`, because Nuxt and Vite Doctor check it.
- **knip** marks production entries and `src` patterns with `!`. Without them, `knip --production` checks no files and still passes.
- **pnpm-workspace.yaml** lists `.` and `docs`, uses `catalogMode: prefer` with every dependency version in `catalog:`, and adds `minimumReleaseAgeExclude` only for packages the org or ViteHub publishes, each with a comment saying why.
- **tsconfig.json** is strict with `noUncheckedIndexedAccess`, `module: nodenext`, `allowImportingTsExtensions` and `erasableSyntaxOnly`, so source imports `./x.ts` and runs on Node without a build.
- **vite-doctor** checks `src/` and the docs app. Any suppression in `doctor.config.json` carries a `reason`. Add `--baseline doctor-baseline.json --new-only` only when you adopt an existing codebase. A new repo starts at zero.
