---
name: repo-superagent
description: Team-oriented GitHub agent. Watch configured repos for @superagent requests from allowlisted authors, turn each into a worktree brief, and let a human ship. Use when the user wants issues turned into PRs without pairing, or says "watch this repo". Default is dry-run. Never mass-PR.
---

# Repo Superagent

Port of [dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) (MIT):
"Take as little human attention as possible, and give as much value as possible."

## The rules that matter

1. Acts only when asked: trigger phrase AND allowlisted author. Everyone else is `ignored`.
2. Unrequested work is dry-run: record what would have been done, do not comment on GitHub.
3. Speak only when a person must act or can use a result: one confirmation, silence, one follow-up.
4. One structured question at a time. Mirror it to [[attention-inbox]].
5. Stop by impact, not effort. Design decisions stop with a question.
6. Never post to GitHub unless `--comment` and not dry_run. Default is local-only.

## Script

`scripts/superagent.py`. Config `~/.zcode/repo-superagent/config.json` (0600, `dry_run: true`).

```bash
python3 scripts/superagent.py init
# edit ~/.zcode/repo-superagent/config.json: repos, allowlist, trigger
python3 scripts/superagent.py filter --text "@superagent fix login" --user YOU
python3 scripts/superagent.py poll
python3 scripts/superagent.py list
python3 scripts/superagent.py work <id>            # brief + worktree, no LLM
python3 scripts/superagent.py work <id> --exec "claude -p \"...\""
python3 scripts/superagent.py work <id> --ship     # only if not dry_run
python3 scripts/superagent.py resolve <id> --note "shipped"
```

States: requested → planning → working → needs_human | shipping → done | failed | ignored | dry_run

## Procedure

1. `init`. Put your GitHub login on the allowlist. Start with one repo.
2. `filter` a sample comment. Empty allowlist always rejects.
3. `poll` (manual or cron). Read `dryrun-list` before any real work.
4. `work` one item at a time. Snapshot with [[checkpoints]] first if the brief will edit files.
5. Ship is the human's. `--ship` is a convenience after they said yes.

## Hard rules

- Max concurrent work items: config, default 2.
- No Feishu. No daemon. Poll is not a background loop inside a turn.
- Will not invent a GitHub token. Uses `gh` if it works, else the token in config.
- Operator starts narrow. Mass PRs are a failure.
