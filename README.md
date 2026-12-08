# setup-coder

Personal config files for Coder workspaces.

## Usage

To update configs in a workspace based on local checkout:

```sh
./update <workspace>
```

`install` is used by Coder during workspace init.

## Agent worktrees

From a repository on the Coder workspace, run:

```sh
agent-worktree core-1234_test
```

This uses `git wtn` to branch from `origin/main`, then creates a Rex session named
`core-1234_test`. All three tabs start in the worktree and use Rex’s default
titles. The middle tab runs Codex and starts active. The first and third tabs
are shells. Running the command again reuses the worktree and session.

## SSH

Recommended local `~/.ssh/config` defaults for remote work:

```sshconfig
Host *
  ServerAliveInterval 30
  ServerAliveCountMax 3
  ControlMaster auto
  ControlPath ~/.ssh/cm/%C
  ControlPersist 10m
```

Create the control socket directory once:

```sh
mkdir -p ~/.ssh/cm
chmod 700 ~/.ssh/cm
```

This keeps dead SSH sessions from hanging forever and makes repeated `ssh`,
`scp`, `rsync`, and Git-over-SSH commands reuse the same connection.

## Clipboard

Remote Neovim uses OSC52 over SSH/tmux so normal `y`/`p` use the local
clipboard via Ghostty. On the local Mac, Ghostty must allow clipboard reads:

```ini
clipboard-read = allow
clipboard-write = allow
```

`clipboard-read = ask` is safer, but normal-mode `p` may prompt or stall.
