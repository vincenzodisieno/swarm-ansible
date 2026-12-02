# ansible

Setup of the Hetzner cluster and the six stacks it exists to carry: Traefik,
OpenBao, WireGuard, Garage, Vaultwarden and the GitHub runners. The machines,
network, firewalls, volumes and floating addresses come from
[Terraform](https://github.com/vincenzodisieno/swarm-terraform); this
repository turns two bare Ubuntu servers into a swarm that can run them, and
reads everything it needs to know from the Hetzner API rather than from a file
listing hosts.

Application stacks deploy from their own repository's CI and read their own
secrets from OpenBao. These six are the platform they land on.

## First run

```sh
ansible-galaxy collection install -r requirements.yml
```

No token is copied anywhere. Every value comes from OpenBao at run time, through
`bin/bao-get`, which asks for the password of the `vincenzo` user once and keeps
the session in `~/.bao-token`. Nothing in this checkout holds a secret.

That store is reached over the VPN, so the tunnel has to be up before anything
here works - including `ansible-inventory`, which is what discovers the hosts.

```sh
ansible-inventory --list                    # proves the tunnel, the store and the API
ansible-playbook bootstrap.yml -e ansible_user=root
ansible-playbook site.yml
ansible-playbook stacks.yml
```

`bootstrap.yml` is the only thing that ever connects as root. It creates the
`deploy` user and stops. `site.yml` connects as `deploy` and locks root out at
the end - reaching that task is itself the proof that the new account works,
which is why the two are separate playbooks and not one.

Deploy a single stack with `ansible-playbook stacks.yml -e stack_only=traefik`.

## Working from another machine

The repository needs nothing installed but Python and Ansible - `bin/bao-get` is
standard library only for that reason. What it cannot carry is what must not be
in it:

- the SSH key the `deploy` user authorises, and an entry pointing at `10.0.1.1`
  and `10.0.1.2` rather than at the public addresses
- the OpenBao password for `vincenzo`
- a WireGuard peer of its own, added to `wireguard_peers` and deployed with
  `stacks.yml -e stack_only=wireguard`

The peer comes first. Without the tunnel there is no SSH and no store, so
nothing else in this list can even be tested.

## Starting from nothing

`genesis.yml` seeds an empty OpenBao and is the only place a value is typed
rather than fetched. It runs after the OpenBao stack is up and after
`bao operator init`, which is done by hand so the unseal keys and the root token
appear on screen and in no log.

It cannot write `s3_access_key` and `s3_secret_key` into `secret/terraform`:
Garage has to exist before it can issue them. Deploy Garage, create a key for
the `terraform-state` bucket, then patch them in - `bao kv patch`, never
`bao kv put`, which replaces the whole secret and drops everything else in it.

## Where the decisions live

Nothing here names a machine. A host's role, which stack's data it holds and
which address it answers on are all read back from labels that Terraform wrote:

| Fact | Written by | Read by |
|---|---|---|
| `role=manager` | server label | inventory group `role_manager`, swarm init |
| `ingress=true` | server label | firewall attachment, Traefik placement |
| `stack=<name>` | volume label | mount at `/mnt/<name>`, Docker node label |
| `subdirs=a.b.c` | volume label | subdirectories under the mount point |
| `stack=<name>` | floating IP label | address configured on `eth0` |

So a database moves machine by changing `server` in the Terraform `volumes` map:
the volume follows, the mount follows, the `stack.<name>=true` node label
follows, and the placement constraint that reads it follows. There is no second
place to remember.

## The swarm is private

Both nodes advertise on `10.0.1.x`, with `--data-path-addr` set as well as
`--advertise-addr` - the first is how nodes reach each other, the second is
where the overlay's own traffic goes, and setting only the first leaves
container-to-container traffic on the public interface. Neither can be changed
on a running cluster, which is why the swarm is created rather than adjusted,
and why `site.yml` fails outright if a node is found advertising a public
address.

## Getting back in when the VPN is down

SSH is reachable through WireGuard, and WireGuard is a container. If it does not
start, or the Docker daemon is down, SSH is not the way in - the Hetzner web
console is. It reaches the machine without any network configuration and is the
deliberate fallback, in place of keeping a second permanent SSH entrance open.
