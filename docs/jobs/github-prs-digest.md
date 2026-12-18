# Contributor Pull Requests

[`digest.py`](../../src/session_ops/github_prs/digest.py) posts one message each weekday morning
listing the open pull requests in session-foundation's repositories whose author is not
a maintainer and which have moved in the last three days — the ones nobody on the team
has a reason to already know about:

| | |
| --- | --- |
| Runs | `session-ops-queue.timer`, Mon–Fri from 10:00 Australia/Melbourne, first in the queue |
| Secrets | `/etc/session-ops/github-prs.env`: `GITHUB_PRS_TOKEN` with no scopes at all, and the channel's webhook |
| Dry run | `session-ops run github-prs-digest --dry-run`; `uv run github-prs-digest --dry-run` from a checkout. On the host, through `systemd-run` as in [deploy/README.md](../../deploy/README.md). |
| Re-run | `systemctl start session-ops@github-prs-digest.service` |
| Logs | `journalctl -u session-ops@github-prs-digest -n 50 --no-pager` |

```
**Contributor pull requests** · last 3 days
🟢 **2** new · ✏️ **1** updated
**36** open from contributors across the org.

**session-desktop**
🟢 [#2001](…) @example-contributor-1 · 12h · 💬1 · Fix a crash when pasting an image
✏️ [#1990](…) @example-contributor-2 · 3h · 💬2 · feat: add a proxy setting
```

🟢 is a PR the digest has not reported in the past year; ✏️ is one it has, which has
moved since. A PR that has not moved is left out entirely, however wide the window. The
backlog line counts every open contributor PR regardless, so a quiet day still says how
much is waiting.

## What counts as moving

`updated_at` moves on changes nobody made to the PR: deleting a base branch retargets
every open PR on it, and leaves no event on their timelines. So `updated_at` only
shortlists; the digest then reads each shortlisted PR's timeline, one request per 100
events, and keeps the PR only if an event other than a mention, subscription or
cross-reference falls inside the window. A commit counts at its committer date, so one
committed before the window and only pushed inside it is missed. Editing a PR's
description leaves no timeline event either, and does not count.

## Weekdays, and the state file

The queue runs `Mon..Fri`, so Monday's run has to cover the weekend — hence a 72-hour
window rather than a daily one. That window overlaps itself by two days on every run,
and [`--state`](../../src/session_ops/github_prs/digest.py) is what stops the overlap being noise: it records
which PRs reached Discord and when each one last moved.

Only what Discord accepted is recorded, so a run that fails on its second message
re-reports that message's PRs on the next run rather than losing them. Every way of
failing to read the state file — missing, unreadable, written by another version —
treats every PR in the window as new: noisy once, never wrong, which is what makes it a
cache rather than something to back up.

### Late, not lost

Two runs can be further apart than 72 hours: April's DST weekend is 73, and a host that
was down runs once when it comes back. So the state also keeps `covered_until`, the time the last run whose every
message Discord accepted *started* its search, and each run reaches back to whichever is
earlier, that or 72 hours ago. A run whose post fails partway, or that fails before
posting, never moves it forward; a dry run writes nothing. The header then names the
actual span (`last 73h`).

With `--state`, then, a PR that moves is reported by the next run that delivers in full,
however long that takes, provided it is still open when that run searches. Three limits:
the reach back stops at `--state-retention-days` (365), past which the state has
forgotten what it reported anyway; a state file that is lost or unreadable falls back to
the plain 72-hour window for one run; and a search cut short at GitHub's 1000 results
can miss the least recently updated PRs. A search that comes back short of its total does
not move `covered_until`, so the next run looks again. One shortfall goes unseen: past 100
open PRs the search is paged, and a PR that closes between two page fetches shifts one
item onto a page already read, with totals that still agree.

One search fetches every open PR in the org and the window is applied to the result
here rather than in the query — that is what buys the backlog count for the cost of a
single query. When the search comes back short of its own total — past GitHub's
1000-result ceiling, flagged `incomplete_results`, or shifted by a PR updated between two
page fetches — the digest says the counts are a floor instead of failing.

## Who is a maintainer

[`maintainers.txt`](../../src/session_ops/github_prs/maintainers.txt), one login per line, matched
case-insensitively. Bot accounts need no entry — every account GitHub types as a `Bot`
is dropped, so a renamed Dependabot stays out on its own.

## What is left out

Forks, archived repositories and private repositories, by checking the search results
against the org's repository list rather than by name — so a repository created today
is covered today and a fork of an upstream project never is. There is no flag to widen
that: private repositories stay out whatever the token can see.

| flag | |
| --- | --- |
| `--window-hours N` | how far back a PR must have moved to be considered (default 72) |
| `--state PATH` | dedup state; without it every PR in the window is new |
| `--state-retention-days N` | forget a PR not reported for this long, so it next reads as 🟢 (default 365) |
| `--dry-run` | print the Discord payload, post nothing |
| `--org`, `--token`, `--webhook` | override the environment |
| `--maintainers PATH` | a different list |

| env var | |
| --- | --- |
| `GITHUB_PRS_TOKEN` | read-only token; no scope at all is needed, the digest reads public repositories only |
| `GITHUB_PRS_DISCORD_WEBHOOK_URL` | the channel it posts to (not needed with `--dry-run`) |
| `GITHUB_PRS_ORG` | optional; defaults to `session-foundation` |

It runs on the same box as the Zendesk digest, under its own user and its own
environment file — see [deploy/README.md](../../deploy/README.md). Its HTTP retries,
Discord posting and dedup state are the same code the Zendesk digest uses, in
[shared/](../../src/session_ops/shared/).

```sh
uv run python -m unittest discover -s tests/github_prs -t .
uv run python -m unittest discover -s tests/shared -t .
```
