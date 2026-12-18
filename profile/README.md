# Words With Agents

Plain principles for working with AI agents.

We build open-source tools to improve agent experience.

- [loadsheet](https://github.com/words-with-agents/loadsheet): inspect, weigh and diagnose your coding agents' context.
- [vite-doctor](https://github.com/words-with-agents/vite-doctor): catch the AI slop your agents ship.
- [hookreply](https://github.com/words-with-agents/hookreply) lets one hook command work across five coding agents.
- [glosslint](https://github.com/words-with-agents/glosslint): lint product terms in code, docs and agent instructions.
- [readerly](https://github.com/words-with-agents/readerly): shape CLI output for whoever reads it, a human, an agent or CI.
- [is-mcp-ok](https://github.com/words-with-agents/is-mcp-ok): check an MCP server's tools against what each MCP client does with them.
- [fleetrc](https://github.com/words-with-agents/fleetrc): the same skills on every agent and every machine.
- [fleethosts](https://github.com/words-with-agents/fleethosts): find your machines over Tailscale and ssh, and run a command on each.
- [fleetjobs](https://github.com/words-with-agents/fleetjobs): run your agents' builds and tests on whichever machine finishes them first.
- [skillrc](https://github.com/words-with-agents/skillrc): write agent config files and sync skills, hooks and MCP servers from git and npm.
- [markshape](https://github.com/words-with-agents/markshape): one schema for a Markdown component that checks the Markdown, types the renderer's props and writes the agent's instructions.

Every repository follows one setup guide, [`.agents/new-repo.md`](https://github.com/words-with-agents/.github/blob/main/.agents/new-repo.md), so a new tool starts with the same layout, CLI, README, docs and release as the rest.

Wittgenstein wrote that the limits of our language are the limits of our world. A team and its agents share a world only when they share words, so we start with where those words live.

We see working with agents as five levels around the model. Progress means moving what works toward the center.

```
┌────────────── 5. Your head ──────────────┐
│  ┌─────────── 4. Your rules ──────────┐  │
│  │  ┌─────── 3. Your project ──────┐  │  │
│  │  │  ┌──── 2. Shared tools ───┐  │  │  │
│  │  │  │  ┌──────────────────┐  │  │  │  │
│  │  │  │  │                  │  │  │  │  │
│  │  │  │  │   1. The model   │  │  │  │  │
│  │  │  │  │                  │  │  │  │  │
│  │  │  │  └──────────────────┘  │  │  │  │
│  │  │  └────────────────────────┘  │  │  │
│  │  └──────────────────────────────┘  │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

<ol>
<li value="5"><strong>Your head:</strong> unwritten knowledge you repeat every session.</li>
<li value="4"><strong>Your rules:</strong> instructions, skills, and memory taking up context every session.</li>
<li value="3"><strong>Your project:</strong> your team's data, settings, and decisions.</li>
<li value="2"><strong>Shared tools:</strong> checks, references, and services any team can install or call.</li>
<li value="1"><strong>The model:</strong> what it learned in training.</li>
</ol>

Most teams stop at levels 4 and 5, so every teammate and agent learns the same things from scratch.

## Move proven fixes inward

Write down what you repeat as a rule or memory, at level 4. Once it holds up, turn it into a check in your project, at level 3, and move it into a shared tool, at level 2, when another project hits the same mistake. A failing check returns a diagnostic that points to the fix, so the agent corrects its work instead of guessing.

## Load less context

Rules, skills, memory, and attached tools take up context even when you do not need them. The agent already reads the work itself, so keep level 4 for what the work cannot say, like a project's goal or tone.

## Define clear atoms

An atom is a small building block with a stable name, like a function in code. It means one thing, with no synonyms. A short note beside it says why it exists, when to use it, and what it relates to. The note loads only when the agent looks it up or a check points to it.

## Keep adapters thin

Define the atoms once, and a thin adapter connects them to whatever system you use. You can switch agents without rebuilding your setup.

## Shrink outer levels

When an inner level improves, delete what it replaces. A better model needs less from your head, and a new check makes a level 4 rule unnecessary.

## Let future models learn

We publish our atoms, diagnostics, and fixes in the open, and we hope this work helps train future generations of models.
