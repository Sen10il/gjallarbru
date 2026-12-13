# Security policy

## Report a problem

Do not open a public issue for a security problem.
Use GitHub's **private vulnerability reporting** (Security tab → "Report a vulnerability").

## Rules for this repo

- No keys, passwords, tokens, real hostnames, IP addresses or WireGuard configs in git. Not even in history.
- Real config stays on each machine with 600 permissions. Only `*.example` templates are committed.
- Every commit is scanned with `gitleaks` first.
- If a secret is committed by mistake, **rotate it**. Deleting the commit is not enough: a public repo can be cloned at any time.
