---
name: new-repo
description: Set up a new Words With Agents repository the way the others are set up.
disable-model-invocation: true
---

# New repo

Every repository in words-with-agents shares one shape: one npm package at the root, a ViteHub Docs site in `docs/`, Vite+ tooling, uppt releases, and the same README. Follow this skill, and the new repo matches the others from its first commit. You won't have to decide the setup again or fix it in follow-up PRs.

The **reference repos** are the source of truth. Copy their files and rename them. Leave the shared parts as they are:

- **whatfrees**: the repo layout, `package.json`, `vite.config.ts`, `knip.jsonc`, `tsconfig.json`, `pnpm-workspace.yaml`, the docs app, and a CLI that ships an agent skill.
- **fleethosts**: `.github/workflows/` (the only repo with all five workflows and the release title). It is also the reference for a library with no CLI.
- **glosslint**: what the docs say: page kinds and lengths, the hero, and the For agents page.

When this skill and a reference repo disagree, follow this skill and list the difference in your PR. The reference repos drift, and this skill records the decisions.

## Steps

1. **Name and claim.** The name is a short lowercase npm word for what the tool works on, such as `fleethosts` or `whatfrees`. Check that it is free on npm and GitHub. Create `words-with-agents/<name>`, private until the first release unless the task says public. Claim the npm name with the `npm-claim` skill.
   Done when the GitHub repo exists and the npm name is yours.
2. **Scaffold.** Copy the layout and config from whatfrees: [references/layout.md](references/layout.md).
   Done when `pnpm install` and `pnpm build` pass and the root holds only the files listed there.
3. **Code.** For a CLI, follow [references/cli.md](references/cli.md).
   Done when `npx <name>` with no arguments does the main job, and `pnpm test` passes.
4. **Brand.** Add `.github/assets/logo.svg` and `.github/assets/favicon.svg`. They follow the family logo system: [references/readme.md](references/readme.md#logo).
   Done when both files render at 16 px and 28 px.
5. **README and AGENTS.md.** Start from [templates/README.md](templates/README.md) and [templates/AGENTS.md](templates/AGENTS.md). The rules are in [references/readme.md](references/readme.md).
   Done when the README has 600 words or fewer, every link in it resolves, and `pnpm lint:words` passes.
6. **Docs.** Build `docs/` and deploy it to `<name>.wordswithagents.com`: [references/docs.md](references/docs.md).
   Done when the site is live, the Console is linked, and `pnpm check:doctor` passes with 0 warnings.
7. **CI, release and repo settings.** Follow [references/release.md](references/release.md).
   Done when `pnpm ready` passes, CI is green on main, the repo settings match the table there, and `0.0.1` is on npm with provenance from the release workflow.
8. **Register it.** Add a T3 Code project with the favicon as its icon, and add the repo to the Words With Agents T3 project. Add one line for the tool to the list in [`profile/README.md`](../../../profile/README.md), with the README's one-line description.
   Done when the org profile lists the repo and its T3 project shows the logo.

The repo is finished when every step above is done. Report each done-condition with its evidence: the command output, URL or PR.
