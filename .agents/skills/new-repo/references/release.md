# CI, release and repo settings

Copy `.github/workflows/` from fleethosts. Every action is pinned to a commit SHA, with its version in a comment. Keep the SHAs as they are, because the copied files are already reviewed and pinned.

## Workflows

| File             | What it does                                                                                                                                                                                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ci.yml`         | `pnpm install`, build, `pnpm check`, `pnpm check:doctor` and the tests, plus the tests again on the lowest Node in `engines`. It uploads `dist`, and the release workflow calls it to verify a tag. Add a `pnpm knip` step as whatfrees has; fleethosts's copy lacks it. |
| `pkg-pr-new.yml` | Publishes every PR as an installable preview on pkg.pr.new. The README's CI badge points at it.                                                                                                                                                                          |
| `pr-title.yml`   | Fails a PR whose title is not a conventional commit, except uppt's own `release/v*` PRs. A squash merge lands the title on main, and uppt builds the changelog and the version bump from those titles.                                                                   |
| `pullfrog.yml`   | The Pullfrog review agent on PRs.                                                                                                                                                                                                                                        |
| `release.yaml`   | uppt: keeps a release PR open, tags and creates the GitHub release when it merges, then publishes to npm.                                                                                                                                                                |

## Releases

- **uppt** (`danielroe/uppt`, the same pinned version in every repo) runs the release. Leave `version` in `package.json` alone. Merging uppt's release PR is the release, and its title is `chore(release): v{version}`, so it passes `pr-title.yml` too.
- **npm publishes through trusted publishing** (OIDC) from the `publish` job in the `npm` environment, with `npm publish --provenance`. No npm token is stored anywhere. Then the job reads the version back from the registry.
- **The first release is `0.0.1`.** An OIDC release can't create a new npm name, so first claim it with the `npm-claim` skill. That publishes a `0.0.0` placeholder and sets the trusted publisher to `words-with-agents/<name>`, workflow `release.yaml`, environment `npm`. Each registry write needs Maxi's security key. Then merge uppt's first release PR. Any other npm change goes through the `npm-write` skill.
- Make the repo public before the first real release, because provenance and the README badges need a public repo.

## Repo settings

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
