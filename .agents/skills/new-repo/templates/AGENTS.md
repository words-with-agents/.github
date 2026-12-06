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
