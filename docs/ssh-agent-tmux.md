# SSH agent forwarding breaks inside tmux

**Symptom:** On a remote host reached over SSH with agent forwarding (`ssh -A`, or `ForwardAgent yes`), git operations against GitHub (`git pull`/`git push` over `git@github.com:...`) fail inside a long-running tmux session — but work fine from a fresh, non-tmux SSH login to the same host. Detaching the tmux session (and working from the outer shell) "fixes" it, but the pane itself remains broken.

**Cause:** Each SSH connection with agent forwarding creates a new temporary socket and sets `$SSH_AUTH_SOCK` to it (e.g. `/tmp/ssh-XXXXXXXX/agent.1234`) for the life of that connection. A tmux pane's environment is set once, when the pane is created, and never auto-updates. If a pane was created under an older SSH connection, `$SSH_AUTH_SOCK` in that pane stays pinned to that connection's socket path. Once the original connection closes, its socket file is deleted, and the pane is left pointing at a dead path — even though a brand-new SSH connection (with a working agent) is happening in parallel.

**Fix:** Use a fixed, never-changing symlink as the agent socket path, and re-point it at the current live socket on every plain (non-tmux) SSH login. tmux panes then always reference the symlink rather than the ephemeral real path.

In `.zlogin` (zsh; only runs for login shells):

```zsh
function link_auth_sock() {
    if [ "$SSH_AUTH_SOCK" = "${HOME}/.ssh/ssh_auth_sock" ]; then
        echo "ERROR: \$SSH_AUTH_SOCK is not forwarded, run $0 from outer shell"
    else
        ln -sf "$SSH_AUTH_SOCK" "${HOME}/.ssh/ssh_auth_sock"
    fi
}

# maintain ssh agent forward in tmux
if [ -n "$TMUX" ]; then
    # inside tmux
    export SSH_AUTH_SOCK="${HOME}/.ssh/ssh_auth_sock"
elif [ -n "$SSH_TTY" -a "$SSH_AUTH_SOCK" ]; then
    # ssh non-tmux login shell
    link_auth_sock
fi
```

How it works:

- Outside tmux, on every fresh SSH login, the real (changing) `$SSH_AUTH_SOCK` gets symlinked to a fixed path: `~/.ssh/ssh_auth_sock`.
- Inside tmux, every pane exports `SSH_AUTH_SOCK=~/.ssh/ssh_auth_sock` — the fixed symlink — instead of a real socket path. Being a symlink, it transparently resolves to whatever socket is currently live.
- As long as you periodically make a plain SSH login to the host (outside tmux) to refresh the symlink, every tmux pane — old or new — resolves through to a working agent again, with no need to kill/recreate panes or the tmux session.

> **Note:** Requires agent forwarding actually enabled for the connection (`ssh -A`, or `ForwardAgent yes` in local `~/.ssh/config` for that host), and GitHub remotes using SSH URLs (`git@github.com:...`), not HTTPS.

### Bash gotcha: don't just port this to `.bash_profile`

Porting the script verbatim to `.bash_profile` (bash's rough equivalent of `.zlogin`) looks right but doesn't work, because tmux panes are the crux of this fix and **tmux does not spawn login shells for new panes/windows by default**. `.bash_profile` only runs for login shells, so:

- Outer SSH login shell → `.bash_profile` runs → symlink gets refreshed. Works.
- tmux panes → started as plain interactive, non-login shells → bash reads `~/.bashrc`, never `~/.bash_profile` → the `$TMUX` branch that points `SSH_AUTH_SOCK` at the fixed symlink never executes → panes keep whatever stale `SSH_AUTH_SOCK` they inherited at creation time.

So the fix silently does nothing inside tmux; only the already-working outer shell gets updated.

**Correct split for bash** — put each branch in the file that actually runs for that context:

`~/.bash_profile` (runs once, for real SSH login shells only):

```bash
function link_auth_sock() {
    if [ "$SSH_AUTH_SOCK" = "${HOME}/.ssh/ssh_auth_sock" ]; then
        echo "ERROR: \$SSH_AUTH_SOCK is not forwarded, run $0 from outer shell"
    else
        ln -sf "$SSH_AUTH_SOCK" "${HOME}/.ssh/ssh_auth_sock"
    fi
}

if [ -z "$TMUX" ] && [ -n "$SSH_TTY" ] && [ -n "$SSH_AUTH_SOCK" ]; then
    link_auth_sock
fi
```

`~/.bashrc` (runs for every tmux pane, since those are non-login interactive shells):

```bash
if [ -n "$TMUX" ]; then
    export SSH_AUTH_SOCK="${HOME}/.ssh/ssh_auth_sock"
fi
```

An alternative fix — `set -g default-command "${SHELL} -l"` in `~/.tmux.conf`, forcing every pane to be a login shell — was considered and rejected: it's a tmux-server-wide setting that re-runs the entire login chain (`/etc/profile` and everything it sources, plus `.bash_profile`) on every new pane/window, which risks slow or non-idempotent startup steps (module-load scripts, `PATH` growing on each split, MOTD/prompt output) repeating on every split, not just once per SSH connection. The `.bashrc`/`.bash_profile` split avoids all of that.

### Launchers: a remote command is not a login shell

The `.bash_profile` refresh only runs for an interactive login. A launcher that opens the session
in one step, e.g. `ssh -t <host> tmux new -A -s <name>`, runs a remote command instead: neither
`.bash_profile` nor `.bashrc` runs on the remote side before tmux, so the symlink keeps pointing at
an old connection's socket. A reboot of the remote host has the same effect (the symlink points at
a deleted socket). Options: relink in the launcher's remote command
(`ssh -t <host> 'ln -sf "$SSH_AUTH_SOCK" ~/.ssh/ssh_auth_sock; exec tmux new -A -s <name>'`), or
by hand in any pane:

```bash
ln -sf "$(ls -t /tmp/ssh-*/agent.* | head -1)" ~/.ssh/ssh_auth_sock && ssh-add -l
```

**Source:** [natefoo/dotfiles `.zlogin`](https://github.com/natefoo/dotfiles/blob/master/.zlogin) (original zsh version)
