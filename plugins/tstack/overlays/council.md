## On Jeff's machine

This section is added by the jeff-mods `tstack` plugin. Where it differs from
the steps above, it wins. Council runs on Jeff's subscriptions, so keep it rare
and short.

- Council is for consequential pull requests only: a production deploy, money,
  credentials, client data or legal text, an agent rule shared across repos,
  or a one-way door. Anything else gets one fresh-context reviewer instead.
- Before a council starts, say which members and rounds it will use, and get
  Jeff's yes. When Jeff asks for council by name, that request is the yes,
  whatever the PR. The round limit below still applies.
- Review before council. Start with one full review of the PR by a single
  fresh-context reviewer. Fix what it finds, then decide whether council is
  still worth running. This review is not a council round.
- Two rounds at most. Round 1 uses all three members. Run round 2 only when
  round 1 found a Blocker or Important finding that was then fixed, and send
  it to Claude and Codex only, on the delta. Stop after round 2 whatever the
  scores, and list what remains for Jeff. This replaces "continue this process
  until all delegates are satisfied" above.
- Members, on Jeff's subscriptions:
  - Claude: Opus 5.5 as a Claude Code subagent with `tools: Read, Glob, Grep`
    and a fresh context. Elsewhere, `claude -p --permission-mode plan --tools
    'Read,Grep,Glob' --model opus --add-dir <repo> "<brief>"`.
  - Codex: Sol, `codex -a never exec -s read-only -m gpt-6.1-sol -c
    'model_reasoning_effort="medium"' -C <repo> -o <reply file> "<brief>"`.
    Use `high` only for a trust boundary or possible data loss.
  - Antigravity: Gemini, round 1 only, because its quota is the smallest. Run
    `agy --mode plan --sandbox --effort high --print-timeout 900s -p "<brief>"`
    from the folder that holds the brief and the files the members read,
    keeping `-p` last so it takes the brief. Label it `Antigravity (Gemini)` in
    the results table, and write `not run` in its round 2 cell. When its quota
    is out, write `not run` and do not substitute another model.
  - The `hill-climb` skill's `references/runtimes.md` has the commands for
    other runtimes and the date each was checked.
- When the user gives a target score, or says "climb" or "until they agree on
  X", use the `hill-climb` skill instead. It hides the target from the judges,
  which this skill does not. Prefer the project's verify skill as the frozen
  check there over its council-of-judges mode, which costs a council per round.
- Give every delegate the same brief. Never show one delegate another's answer
  or an earlier round's scores, and keep commit logs and earlier reviews out of
  the folder the judges read.
- A finding about code counts only when you reproduce it with a command that
  fails on the current head.
