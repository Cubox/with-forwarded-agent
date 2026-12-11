# with-forwarded-agent

Run one command on a Mac using an SSH agent forwarded from another machine.
This is useful in long-running shells and remote coding sessions where
`SSH_AUTH_SOCK` is missing or points to a disconnected session.

## Install on the remote Mac

The script expects Homebrew Python 3 at `/opt/homebrew/bin/python3` and the
macOS OpenSSH layout with `/usr/libexec/sshd-session` and forwarded sockets
under `~/.ssh/agent/`. It uses the Python standard library and system tools.

```sh
mkdir -p "$HOME/.local/bin"
install -m 700 with-forwarded-agent "$HOME/.local/bin/with-forwarded-agent"
```

Put `~/.local/bin` on your PATH. Keep an SSH session with agent forwarding
open to the Mac. Only forward your agent to a host you trust.

## Usage

```sh
with-forwarded-agent git commit -m 'fix: handle an empty response'
with-forwarded-agent git -C path/to/repo push
with-forwarded-agent ssh host
with-forwarded-agent --fingerprint SHA256:... ssh host
```

The helper checks the inherited socket first if it belongs to a verified SSH
session, then checks the other candidates in order of most recent modification.
It can select a different session belonging to the same macOS user.

For Git signing commands such as `git commit`, the helper looks up
`user.signingkey` in the target checkout. Configure it as an SSH public key
or the path to a `.pub` file. For SSH and Git transport, the helper selects
the first agent listing any keys unless you pass `--fingerprint`. That option
selects an agent advertising the key, without limiting which keys SSH offers.

## Reading the result

```text
with-forwarded-agent: socket reachable, required key listed
```

This stderr message means the agent listed the requested key. Signing can
still require an unlock or approval on the originating machine. Once an
agent is selected, the helper runs the command exactly once. Its output
and exit status pass through unchanged, and the parent shell keeps its
original environment.
