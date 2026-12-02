# CLAUDE.md

Ansible for the two-node Hetzner swarm and the platform stacks it carries.
`README.md` explains the run order, where each decision lives and how to get back
in when the VPN is down; read it before changing a playbook.

No secret is ever written into this checkout: every value comes from OpenBao at
run time through `bin/bao-get`. A new secret goes into the store and is referred
to by name here.

## The public copy

This repository stays private because its early history holds credentials that
have since been revoked. What the world sees is a separate repository,
https://github.com/vincenzodisieno/swarm-ansible, built by
`/home/lh/Documents/progetti/public-export/export.sh`: a fresh clone of the local
`master` with the paths listed in the script removed from every commit, then
scanned with gitleaks. The rewrite is deterministic, so each update is a
fast-forward.

Keep it current. Whenever a session ends with commits that the public copy
lacks, propose the update to the owner:

```bash
cd /home/lh/Documents/progetti/public-export
./export.sh ansible
git -C out/ansible fetch -q public
git -C out/ansible log --oneline public/master..master   # what would go out
git -C out/ansible push public master
```

The export reads committed history only, and the push publishes, so it waits
for the owner's go-ahead. A file that must never go public is added to the
script's path list before the next export, not deleted from the public copy
afterwards. If the push is ever rejected as non-fast-forward, the export itself
changed: find out why before forcing anything.
