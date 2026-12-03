# Repo Superagent

Team-oriented GitHub agent for ZCode: watch a repo, turn allowlisted `@superagent` requests into worktree briefs, let a human ship.

> **Attribution**: philosophy and work-item shape from
> [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) (MIT).
> Server-mode idea from AntiGem. Independent Python implementation. Not a daemon. Default dry-run.

## Why

Pair-programming agents wait for you to type. This one listens for a trigger on GitHub issues, works in its own worktree, and replies only when you must act or can use a result. Unrequested work is recorded, not posted.

## How it works

| Piece | What it does |
|-------|--------------|
| Config | `~/.zcode/repo-superagent/config.json` (0600), `dry_run: true` |
| CLI | `init`, `poll`, `list`, `show`, `work`, `resolve`, `dryrun-list`, `filter` |
| States | requested → planning → working → needs_human / shipping → done / failed / ignored / dry_run |
| Ship | Human runs `gh pr create` (or `--ship` after they said yes) |

## Install

Already in `~/.zcode/workspace/default/plugins/repo-superagent`. Restart ZCode or Plugin Marketplace → Get.

## Try it

```bash
python3 skills/repo-superagent/scripts/superagent.py init
# put your login on the allowlist
python3 skills/repo-superagent/scripts/superagent.py filter --text "@superagent fix login" --user YOU
python3 skills/repo-superagent/scripts/superagent.py poll
```

## Requirements

Python 3 stdlib. `gh` or a GitHub token for `poll`. `git` for worktrees.

## Limits

No Feishu. No background daemon. Will not comment on GitHub without `--comment` and `dry_run: false`. Starts narrow or it is a failure.

---

<p align="center">
  <a href="https://z.ai/subscribe?ic=R0K78RJKNW"><img alt="z.ai coding plans - 10% OFF coupon" src="https://img.shields.io/badge/z.ai%20coding%20plans-10%25%20OFF%20coupon-blueviolet" /></a>
  <a href="https://zcode.z.ai/invite/ALWM9JUA"><img alt="Try ZCode free" src="https://img.shields.io/badge/Try%20ZCode-free%20invite-0969da" /></a>
</p>

## License

MIT. See LICENSE.
