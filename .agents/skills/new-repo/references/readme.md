# README, logo and AGENTS.md

## README

Start from [../templates/README.md](../templates/README.md). Its order is fixed, so a reader who knows one org README can find their way in any other:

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

## Logo

- `.github/assets/logo.svg` and `.github/assets/favicon.svg`. The docs site copies both from there at build time, and the T3 Code project uses the favicon, so the README, the site and T3 Code always show the same mark.
- Use the shape fleethosts, skillrc and whatfrees share: a `viewBox="0 0 32 32"`, flat paths with no gradients or shadows, an ink class `.i` (`#1c1c1a`, dark `#ececea`) and at most one accent block `.a`, and a `<title>` with the name. The dark colors come from `@media (prefers-color-scheme: dark)` inside the SVG, so one file works on GitHub, npm and the docs in both themes.
- **Each tool has its own accent color**, one no other tool uses, so the marks tell apart in a row of favicons. Cobalt is the org's color, so no tool uses it.
- The mark shows what the tool works on (hosts as a row of hulls, skills as a sail, freed space as an opened ring) and contains no letters. It has to read at 16 px.
- Make three options as prototypes and let Maxi pick one before committing.

## AGENTS.md

Start from [../templates/AGENTS.md](../templates/AGENTS.md). Every org repo uses the same four parts:

- **Rules**: the invariants a change must keep, each with its reason.
- **Easy to break**: the traps in this code a newcomer would hit, each with where it lives.
- **Quick checks**: a table of "when you change X, run Y", using the `package.json` script names.
- **Conventions**: the shared bullets from the template, plus the repo's own.

Keep it to what the code, the config and `--help` can't tell an agent: the reasons, the traps and the unwritten conventions. Point to `.agents/glossary.md` for product terms.
