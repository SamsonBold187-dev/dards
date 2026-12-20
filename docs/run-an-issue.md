# Run one issue through the factory

A short path from an issue written in Markdown to a merged change. For the full
setup, the Windows details and how merging works, see
[local-mode.md](local-mode.md).

Commands are for Git Bash, macOS or Linux. In PowerShell, write `.\fx.cmd`
instead of `./fx`.

## 1. Check the machine

```bash
./fx doctor
```

It checks Python, git, pytest, ruff and Claude Code, and whether
`factory/checks.sh` passes. Fix anything it reports before going on.

## 2. Set up a sandbox

The factory merges into an `origin` repository on disk, not into the remote you
cloned from. `./fx setup` does this to the current checkout: it **renames your
current `origin` to `upstream`**, creates `<checkout>.git` next to the checkout
as the new `origin`, and copies the demo issues into `factory/issues/`.

If you don't want your working checkout changed, make a separate copy and work
there:

```bash
factory/local-setup.sh ~/factory-demo
cd ~/factory-demo
```

Otherwise, in the checkout, on `main`:

```bash
./fx setup
```

## 3. Write the issue

An issue is a file `factory/issues/<number>.md`. The number is the file name
and must not already be used; the demo issues take 1 to 7.

```markdown
---
title: Show the cleared volume next to each hourly price
state: open
labels: factory
author: you
created: 2026-12-18T09:00:00Z
---

What you want built, in plain words. Say what should happen, not how to code it.
```

`labels: factory` queues it. Without that label the factory ignores the file,
and `./fx queue <number>` adds it later.

Or let `fx` write the file and queue it for you:

```bash
./fx new "Show the cleared volume next to each hourly price" What you want built.
```

Check that it is listed and queued:

```bash
./fx issues
./fx status
```

## 4. Run it

Watching, in Claude Code (recommended):

```bash
./fx up        # dashboard, optional
./fx run 8     # only issue 8; leave the number out to run the whole queue
```

This opens Claude Code and types `/factory run 8`. Accept the trust prompt the
first time: without it, the hooks that keep each agent inside its job are off.

Unattended, by a script:

```bash
./fx drive 8
```

Every agent then runs as a headless `claude -p` process with your credentials.
Use it only in a container, with `max_cost_usd` set in `factory/config.json`.

The issue goes through intake → spec → build → gate → review → approve. The
factory writes its comments into the bottom of the issue file and keeps each
stage's files in `factory/jobs/<job-id>/`.

## 5. Handle the result

| The job ends in | What it means | What you do |
|---|---|---|
| `merged` | Approved and merged into `main` on `origin` | `git pull` in the checkout to see it |
| `needs-info` | Intake asked a question | Answer it: `./fx answer <job> <your answer>`, then `./fx run` |
| `needs-human` | Escalated, high risk, over budget or out of rounds | `./fx show <job>`, then `./fx approve <job>`, `./fx feedback <job> <instructions>` or `./fx reject <job> <reason>` |
| `rejected` | Intake judged it out of scope | Rewrite the issue, or leave it |

`<job>` is the issue number or the job id that `./fx status` shows.

## 6. Start again

```bash
./fx reset
```

It throws away the jobs, their branches and merges, and puts the issues back.
Your changes to `factory/config.json`, `factory/checks.sh`, `.claude/` and
`AGENTS.md` are kept. It lists what it will delete and asks first.
