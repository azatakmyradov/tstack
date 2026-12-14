# tstack

The agent skills I use every day, cleaned up so anyone can use them. They work
in Claude Code and Codex. Some use [T3 Code](https://github.com/pingdotgg/t3code)
features when they are available and fall back to native tools when they are
not.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `full-send` | "full send" | Takes a change to a merged PR with nobody watching: proves it, reviews it, files it, babysits it, merges it. |
| `full-stop` | "full stop" | Same as `full-send`, but stops when the PR is ready for you to merge. |
| `council` | "council" | Gets review from three models from different providers, and loops until they agree. |
| `orchestrate` | `$orchestrate` or `/orchestrate` (manual) | Coordinates work in a named thread group, tracks decisions and dependencies, and verifies results. |
| `sol-loop` | "sol loop" | Reviews a change with GPT Sol in a loop until both agents agree. |
| `no-comments` | "no comments" | Sends a comment-hating subagent at the diff, deletes the comments it does not need, and fixes the code they excused. Adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack). |
| `file-pr` | "file a PR" | Files a short PR that leads with the problem, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots, and fixes the real findings. |
| `modernize` | "modernize" | Rebases an old PR and decides if it should still exist. |
| `catch-up` | "catch up" | Gets you back into an old thread: drops and cleans up obsolete work, or modernizes it and summarizes where it stands. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |

Some skills call others. Install the ones they need too:

- `full-send` uses `no-comments`, `sol-loop`, `file-pr`, and `babysit-pr`.
- `full-stop` uses `full-send`.
- `takeover` uses `modernize`, `file-pr`, `babysit-pr`, and `leaving-pr-comments`.
- `file-pr`, `babysit-pr`, `modernize`, and `catch-up` use `leaving-pr-comments`.

## Install

```bash
git clone https://github.com/t3dotgg/tstack
cd tstack
./skill.sh install
```

`skill.sh` symlinks every `skills/*` directory into `~/.claude/skills/`
(Claude Code) and `~/.codex/skills/` (Codex), so a `git pull` updates them in
place. It respects `CLAUDE_CONFIG_DIR` and `CODEX_HOME`. Existing files and
directories that aren't symlinks are skipped, so your own copies are safe.

- `./skill.sh install --project /path/to/repo` installs into that repo's
  `.claude/skills/` and `.agents/skills/` instead.
- `./skill.sh install --dry-run` shows what would change.
- `./skill.sh uninstall` removes only the links that point back here.

To install a single skill by hand, copy or link its directory, for example
`cp -R skills/file-pr ~/.claude/skills/`.

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.
- `council` and `sol-loop` need subagents on other providers' models. T3 Code
  does this with `delegate_task`. Otherwise you need a harness that can run
  those models.

## Make them yours

These are starting points. Edit them. Put personal settings, like which models
sit on your council, in your `CLAUDE.md` or `AGENTS.md`, so you can update the
skills without losing them.

## License

[MIT](LICENSE)
