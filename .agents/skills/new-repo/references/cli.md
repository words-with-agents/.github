# CLI

Most org tools are read by coding agents as often as by people, so every CLI follows readerly's model: it detects the reader and shapes the output for that reader. whatfrees is the reference; copy `src/cli.ts` and `src/main.ts`.

- **Output goes through readerly.** Use `createOut`, `readerFlags` and `FailureError`/`failure` for every line the command prints. The only exception is `--version` in `src/cli.ts`. readerly decides whether a person, an agent, CI or a program asking for `--json` is reading. It also caps the output for agents, with a `hidden:` footer and `--full`, so a long report does not flood the agent's context. Maxi asked for "the philosophy of readerly" in every CLI: [readerly.loadsheet.dev/guide/agents](https://readerly.loadsheet.dev/guide/agents).
- **Arguments go through `node:util` `parseArgs`.** It is built into Node, adds no dependency, and is what fleetrc, is-mcp-ok, loadsheet and whatfrees use. Wire it to readerly as in [Wire your argument parser](https://readerly.loadsheet.dev/guide/installation#wire-your-argument-parser).
- **The bare command does the main job.** `npx <name>` with no arguments runs what most people came for, as `npx whatfrees` does. Add a subcommand only for a second job that takes different input, such as `whatfrees check <path>`. Maxi questioned is-mcp-ok's `mcp` subcommand because it added a word and did no job of its own.
- **`src/cli.ts` stays tiny.** It answers `--version` from `package.json`, then imports `./main.ts` lazily. This keeps `--version` fast and lets tests import `main(argv)` and check its exit code without spawning a process.
- **`--json` prints a versioned document**, `"schema": "<name>/<thing>@1"`, exported from `<name>/schema`. Agents and tests rely on that shape, so a breaking change bumps the version.
- **Exit codes are readerly's:** 0 ok, 1 failed, 2 change the invocation, 3 and up the tool's own. The table is in [Exit codes](https://readerly.loadsheet.dev/guide/failures#exit-codes). Code 2 tells an agent that rerunning the same command gives the same result.
- **Usage text** is a plain template string in `main.ts`: one line on what the tool does, then the usage lines, then the options. It is what `--help` prints and what the docs' CLI reference copies.
- **Ship a skill when agents run the CLI.** Put it at `skills/<name>/SKILL.md` in the Agent Skills format, add `"skills"` to `files`, and link it from the README's For agents section. Its description lists the situations that call for the tool, such as "the disk is full", so an agent finds it without knowing the tool's name.

A library without a CLI, like readerly, skillrc or fleethosts, skips this file. Its README says which package is its CLI, if one exists.
