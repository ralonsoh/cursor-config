---
name: rhoso-crc
description: >-
  Deploy a full RHOSO environment (18.x, 19.x, or upstream quay) on CRC
  (CodeReady Containers) on a remote baremetal host: host prerequisites,
  pull secret, CRC VM, OpenStack control plane, and EDPM compute/networker
  nodes via install_yamls. Covers picking the install_yamls branch and the
  operator source (Red Hat catalog vs quay index). Use when the user asks to
  deploy CRC, deploy RHOSO on CRC, create a CRC-based OpenStack environment,
  or mentions rhoso-crc, install_yamls make targets, or EDPM nodes on CRC.
---

# RHOSO on CRC deployment

Deploys OpenStack Services on OpenShift (RHOSO 18.0) inside a single CRC VM
plus EDPM VMs, on a remote lab host, using
[install_yamls](https://github.com/openstack-k8s-operators/install_yamls).

## Information to request before starting

Ask the user (use AskQuestion) for anything not already known:

1. **Target host** — SSH alias from `~/.ssh/config`. Requirements: RHEL 9.x,
   >= 24 free CPUs, >= 96 GB free RAM, >= 400 GB
   free disk, no conflicting running VMs (`virsh --connect qemu:///system
   list --all`).
2. **Pull secret** — JSON from
   https://console.redhat.com/openshift/create/local. MUST contain a valid
   `registry.redhat.io` entry; test it (see Step 0) before deploying.
   A pull secret known to work on another host may be reused.
3. **Sizing (defaults in parentheses)**: CRC CPUs (16), CRC memory in GB
   (64), CRC disk GB (200), number of computes (0 — EDPM optional),
   number of networkers (0), per-node VCPUs (8), RAM GB (24 compute /
   24 networker), disk GB (75).
4. **Deployment user** (default `ospng`) — created with passwordless sudo
   and SSH key access.
5. **install_yamls branch / release series** — which `rhos-<n>` generation
   to deploy. Do NOT default silently. If the user does not know, list the
   available release branches and ask (see "Selecting the release series"
   below). The branch decides the *tooling* and the default catalog tag; it
   does not by itself pin the operator version.
6. **Operator source** — `redhat` (Red Hat catalog, downstream release) or
   `quay` (upstream continuous `alpha`). Ask explicitly; this is the single
   lever that decides the OpenStack version actually deployed. See
   "Selecting the operator source" below.
7. **Operator version** — once the source is known, list what that catalog
   actually offers and confirm the choice with the user. For `redhat` this
   is a channel/CSV (e.g. `stable-v1.0` → `openstack-operator.v1.24.0`); for
   `quay` it is an index tag (e.g. `latest`, `19.0-beta-latest`).

Do not start CRC deployment until the pull secret passes the validation in
Step 0. An invalid `registry.redhat.io` entry blocks `make openstack` with
openshift-marketplace catalog pods in `ImagePullBackOff`.

Items 5-7 are mandatory and must not be guessed: choosing the wrong
operator source silently deploys the wrong OpenStack release (for example a
`quay` `alpha` index installing a 2026.2 build when 18.0 was requested).

## Selecting the release series (install_yamls branch)

install_yamls publishes **no version tags** — only branches. It carries
`-latest` Docker tags, not release tags, and `x.y.z` images live in the
registries, not in this repo. So "which version of install_yamls" always
means "which branch".

List the release branches (run anywhere with network access):

```bash
git ls-remote --heads https://github.com/openstack-k8s-operators/install_yamls.git \
  | awk '{print $2}' | sed 's#refs/heads/##' \
  | grep -E '^[0-9]+(\.[0-9]+)+(-(fr[0-9]+|beta|proposed))?$|^[0-9]+-stable$|^(main|stable)$' \
  | sort -V
```

Verified output (Dec 2026):

```
18-stable              # 18.x maintenance branch — use for RHOSO 18.0
18.0-fr1 … 18.0-fr7    # feature-release snapshots
18.0.0-proposed        # 18.0 GA proposal
19.0-beta              # 19.x
main                   # upstream dev — NOT a release
stable                 # legacy
```

Ask the user which series, then clone and keep the branch recorded for the
rest of the run:

```bash
git clone -b <branch> https://github.com/openstack-k8s-operators/install_yamls ~/install_yamls
git -C ~/install_yamls log -1 --format='%h %ci %s'    # record the exact commit
```

For a reproducible run pin the commit instead of a moving branch:

```bash
git -C ~/install_yamls checkout <sha>
```

**What the branch does and does not do.** It decides the Makefile, the
target set, and the default catalog tag (`OPENSTACK_K8S_TAG ?=
<branch>-latest` on release branches). It does **not** select the operator
version — `18-stable` still leaves `REDHAT_OPERATORS ?= false`, and
`scripts/gen-olm.sh` then falls back to `channel=alpha` on the quay index.
Selecting only a branch is the most common way to end up on the wrong
release. Fix the source explicitly (next section).

## Selecting the operator source

Two independent knobs, both consumed by `scripts/gen-olm.sh` when it writes
`out/<operator-namespace>/openstack/op/subscription.yaml`:

| Knob | Variable | Values |
| ---- | -------- | ------ |
| Catalog | `OPERATOR_SOURCE` | `redhat-operators` \| `openstack-operator-index` |
| Channel | `OPERATOR_CHANNEL` | `stable-v1.0` \| `alpha` |

`install_yamls` sets both from a single switch, `REDHAT_OPERATORS`:

```makefile
REDHAT_OPERATORS ?= false
ifeq ($(REDHAT_OPERATORS), true)
	OPERATOR_CHANNEL          ?= stable-v1.0
	OPERATOR_SOURCE           ?= redhat-operators
	OPERATOR_SOURCE_NAMESPACE ?= openshift-marketplace
endif
```

Confirm the resolution before deploying. This probe prints the effective
values (run in `~/install_yamls`):

```bash
printf 'include Makefile\nprobe:\n\t@echo "channel=[$(OPERATOR_CHANNEL)] source=[$(OPERATOR_SOURCE)]"\n' > /tmp/probe.mk
make -s -f /tmp/probe.mk probe                          # → [] []   (falls back to alpha/quay)
make -s -f /tmp/probe.mk probe REDHAT_OPERATORS=true    # → [stable-v1.0] [redhat-operators]
```

Empty values in the first case are expected and are the trap: `gen-olm.sh`
then uses `OPERATOR_CHANNEL:-alpha` / `OPERATOR_SOURCE:-openstack-operator-index`.

### What each source actually carries

| | `redhat` (`redhat-operators`) | `quay` (`openstack-operator-index`) |
| - | ----------------------------- | ----------------------------------- |
| Channel | `stable-v1.0` | `alpha` |
| CSV (Dec 2026) | `openstack-operator.v1.24.0` | `openstack-operator.v19.0.0` |
| Operator images | `registry.redhat.io/rhoso-operators/*` | `quay.io/openstack-k8s-operators/*` |
| Service images | `registry.redhat.io/rhoso/*` | `quay.io/openstack-s2i-containers/*` |
| OpenStack version | RHOSO 18.0 (e.g. `18.0.24`) | upstream continuous (e.g. 2026.2) |
| Pull secret needed | yes | no |

Both catalogs ship **a single** `openstack-operator` package containing all
per-service operators as `relatedImages`. There is no separate
`neutron-operator` package to subscribe to in either catalog.

### Retrieving the possible versions

**Red Hat — list the real image versions.** The `rhoso` registry is
version-tagged, so this is a genuine list (21 versions Dec 2026):

```bash
skopeo list-tags --authfile ~/pull-secret.txt \
  docker://registry.redhat.io/rhoso/openstack-neutron-server-rhel9 \
  | jq -r '.Tags[]' | grep -E '^[0-9]+\.[0-9]+\.[0-9]+$' | sort -V
```

Verified output: `18.0.0 18.0.1 18.0.2 18.0.3 18.0.4 18.0.6 18.0.7 18.0.8
18.0.9 18.0.10 18.0.11 18.0.12 18.0.13 18.0.14 18.0.15 18.0.16 18.0.17
18.0.18 18.0.21 18.0.22 18.0.24` (note the gaps: `.5`, `.19`, `.20`, `.23`
were never published as tags).

Inspect one without pulling it:

```bash
skopeo inspect --authfile ~/pull-secret.txt --no-tags \
  docker://registry.redhat.io/rhoso/openstack-neutron-server-rhel9:18.0.22
```

**These are image versions, not selectable operator versions.** The CSV
pins images by digest, and the channel advertises only `v1.24.0` (→
`18.0.24`). Do not promise the user that `install_yamls` can install
"18.0.22" — it cannot. The tags are for inspection and for per-image
overrides via `OpenStackVersion.spec.customContainerImages`.

**Red Hat — list the operator CSV the catalog offers:**

```bash
oc get packagemanifest openstack-operator -n openshift-marketplace \
  -o jsonpath='{range .status.channels[*]}{.name}{" -> "}{.currentCSV}{"\n"}{end}'
```

Expect exactly one line: `stable-v1.0 -> openstack-operator.v1.24.0`.

**Quay — list the index tags.** Most tags are commit SHAs and CI noise
(3264 total, 57 named, several nonsense such as `foo-latest`), so filter
hard:

```bash
skopeo list-tags docker://quay.io/openstack-k8s-operators/openstack-operator-index \
  | jq -r '.Tags[]' \
  | grep -E '^(main|stable|latest|(([0-9]+-stable)|([0-9]+\.[0-9]+(-(fr[0-9]+|beta))?)|([0-9]+\.[0-9]+\.[0-9]+-proposed))-latest)$' \
  | sort -V
```

Verified output:

```
18-stable-latest
18.0-fr1-latest … 18.0-fr7-latest
18.0.0-proposed-latest
19.0-beta-latest
latest
```

**Quay `18-*` tags are stale — do not use them for 18.0.** Decoding the FBC
inside the published index images:

| Index tag | Bundle it contains |
| --------- | ------------------ |
| `latest` | `openstack-operator.v19.0.0` |
| `19.0-beta-latest` | `openstack-operator.v19.0.0` |
| `18-stable-latest` | `openstack-operator.v0.8.0` (stale) |
| `18.0-fr7-latest` | `openstack-operator.v0.7.0` (stale) |

So on quay only `latest` / `19.0-beta-latest` are usable, and both are
19.x. There is **no working way to get RHOSO 18.0 from quay** — use the
Red Hat catalog for 18.0.

`skopeo list-tags` on quay needs no credentials, but podman/skopeo may fail
before reaching the network: `reading JSON file
"/run/containers/<uid>/auth.json": permission denied`. The cause is the
root-owned `/run/containers` (mode `0700`) being unreadable for a non-root
user, not a registry problem. Either point skopeo at a file you own or
give it a writable runtime dir:

```bash
REGISTRY_AUTH_FILE=$HOME/pull-secret.txt skopeo list-tags docker://...
# or
XDG_RUNTIME_DIR=/run/user/$(id -u) skopeo list-tags docker://...
```

`registry.redhat.io` needs `--authfile` regardless.

**Inspect what a bundle actually ships** (the definitive check of which
OpenStack version you will get):

```bash
oc get csv -n openstack-operators -o json | jq -r \
  '.items[].spec.relatedImages[] | select(.name|test("neutron-server")) | .image'
# registry.redhat.io/rhoso/openstack-neutron-server-rhel9@sha256:…  (18.0)
# quay.io/openstack-s2i-containers/openstack-neutron-server@sha256:…  (upstream)
```

## Connection pattern

Use the `remote-vm` skill pattern: all commands on the target host run in a
tmux session named `cursor` (create as root if needed, then use
`su - <user> -c '...'` inside it, or create the session as the deployment
user). Long-running `make` steps: launch non-blocking, poll the log file for
an EXIT/DONE marker. The user watches with `tmux attach -t cursor`.

## Workflow

```
Task Progress:
- [ ] Step 0: Validate host + pull secret
- [ ] Step 1: Host prerequisites (packages, deployment user)
- [ ] Step 2: Pull secret + clone install_yamls (selected branch) + download_tools
- [ ] Step 3: Deploy CRC
- [ ] Step 4: Login + attach default interface
- [ ] Step 5: EDPM VMs (optional; computes and/or networkers)
- [ ] Step 6: Control plane (crc_storage, input, openstack, openstack_init, openstack_deploy) — with the configured operator source
- [ ] Step 7: EDPM dataplane deployment
- [ ] Step 8: Verification
- [ ] Step 9: Print handover summary (versions, OC login, node access)
- [ ] Teardown (destructive; separate procedure below)
```

### Step 0: Validate host + pull secret

```bash
# host checks
nproc; free -g; df -h /
virsh --connect qemu:///system list --all        # resources + no conflicts
dnf repolist                                     # beaker repos or registered

# pull secret validation (decodes registry.redhat.io auth and logs in)
AUTH=$(python3 -c "import json,base64; d=json.load(open('pull-secret.txt')); print(base64.b64decode(d['auths']['registry.redhat.io']['auth']).decode())")
echo "$AUTH" | cut -d: -f2- | podman login registry.redhat.io -u "$(echo "$AUTH" | cut -d: -f1)" --password-stdin
# expect: Login Succeeded!
```

If login fails, stop and ask the user for a fresh pull secret. A malformed
username like `|uhc-pool-...` (empty account part) means a bad copy.

### Step 1: Host prerequisites

```bash
dnf -y install ansible-core git golang libguestfs-tools dbus-x11 \
    libvirt libvirt-daemon libvirt-client qemu-kvm qemu-img libxml2 jq \
    virt-install make podman tmux
systemctl start libvirtd && systemctl enable libvirtd

id <user> 2>/dev/null || useradd <user>
echo '<user> ALL = (ALL) NOPASSWD: ALL' > /etc/sudoers.d/<user>
chown root:root /etc/sudoers.d/<user>; chmod 0600 /etc/sudoers.d/<user>
loginctl enable-linger <user>
mkdir -p /home/<user>/.ssh; chmod 0700 /home/<user>/.ssh
cp /root/.ssh/authorized_keys /home/<user>/.ssh/   # only useful if it holds a key the user can SSH with
chown -R <user>: /home/<user>/.ssh; chmod 0600 /home/<user>/.ssh/authorized_keys
```

Note: `libxml2` (xmllint) and `jq` are required by install_yamls scripts but
often missing from older runbooks.

### Step 2: Pull secret + repo + tools (as deployment user)

```bash
echo '<pull secret json>' > ~/pull-secret.txt && chmod 600 ~/pull-secret.txt

# Clone the branch chosen in "Selecting the release series" (e.g. 18-stable).
# Do NOT leave this at the default: 'main' is upstream dev, not a release.
git clone -b <branch> https://github.com/openstack-k8s-operators/install_yamls ~/install_yamls
git -C ~/install_yamls log -1 --format='%h %ci %s'   # record for reproducibility

cd ~/install_yamls/devsetup && make download_tools  # kubectl, kustomize, operator-sdk, opm, yq... into ~/bin
# NOTE: download_tools does NOT install crc or oc. The crc binary is fetched
# by 'make crc' itself (devsetup/scripts/crc-setup.sh downloads it from
# CRC_URL when not already on PATH); oc comes from ~/.crc/bin/oc after CRC is
# deployed, via 'eval $(crc oc-env)'.
```

Make the pull secret available to skopeo/podman for the version queries in
"Selecting the operator source", and avoid the root-owned `/run/containers`
permission error:

```bash
echo 'export REGISTRY_AUTH_FILE=$HOME/pull-secret.txt' >> ~/.bashrc
```

Immediately after cloning, resolve the operator source and confirm it with
the user before any deployment step (see the probe in "Selecting the
operator source"):

```bash
cd ~/install_yamls
printf 'include Makefile\nprobe:\n\t@echo "channel=[$(OPERATOR_CHANNEL)] source=[$(OPERATOR_SOURCE)]"\n' > /tmp/probe.mk
make -s -f /tmp/probe.mk probe                        # quay  → [] []
make -s -f /tmp/probe.mk probe REDHAT_OPERATORS=true  # redhat → [stable-v1.0] [redhat-operators]
```

### Step 3: Deploy CRC (~20-40 min)

```bash
cd ~/install_yamls/devsetup
# MEMORY=<gb> is in GB; the shell expands $((GB*1024)) to MiB because
# 'crc config set memory' (called by devsetup/scripts/crc-setup.sh) expects MiB.
PULL_SECRET=$HOME/pull-secret.txt CPUS=<cpus> MEMORY=$((<mem>*1024)) DISK=<disk> make crc
```

If CRC was already deployed with a wrong memory size, fix it without a
redeploy (config is only read at start):

```bash
crc config set memory 65536   # 64 GB in MiB
crc stop -f && crc start
```

### Step 4: Login + attach interface

```bash
eval $(crc oc-env)            # REQUIRED: puts oc in PATH for all later steps
# NOTE: the line is `KUBEADMIN_PWD ?= <pwd>` — `cut -d= -f2` keeps the leading
# space and oc login then fails with "Only the server URL may be specified".
KPWD=$(sed -n 's/^KUBEADMIN_PWD.*=[[:space:]]*//p' ~/install_yamls/.secrets.env | tr -d '"')
oc login -u kubeadmin -p "$KPWD" https://api.crc.testing:6443
make crc_attach_default_interface
```

The kubeadmin password is auto-generated into `.secrets.env` — never assume
a hardcoded one.

`crc_attach_default_interface` may end with
`error: Requested operation is not valid: there is an existing dhcp host
entry in network 'default'` on a **re-deploy** over a host whose libvirt
`default` network was never wiped. Harmless if
`virsh --connect qemu:///system domifaddr crc` already shows
`192.168.122.10` — the interface is attached. To clear it before redeploying:
`virsh --connect qemu:///system net-update default delete ip-dhcp-host
"<host mac='52:54:00:11:11:10' ip='192.168.122.10'/>" --config --live`.

### Step 5: EDPM VMs (optional, as deployment user, in devsetup/)

`make edpm_compute` / `make edpm_networker` shell out to `oc` (via
`scripts/gen-ansibleee-ssh-key.sh`, which creates the ansible SSH key secret).
Without `oc-env` they die with a bare `make: *** Error 127` and no useful
message. Export it first:

```bash
eval $(crc oc-env)          # REQUIRED: gen-ansibleee-ssh-key.sh calls bare oc
cd ~/install_yamls/devsetup
export EDPM_TOTAL_NODES=<n>
# sizes are per node and match the sizing defaults (8 vCPU / 24 GB / 75 GB):
EDPM_COMPUTE_VCPUS=8 EDPM_COMPUTE_RAM=24 EDPM_COMPUTE_DISK_SIZE=75 make edpm_compute
# networkers (IPs start at 192.168.122.200; computes at .100 — no collision):
export EDPM_TOTAL_NETWORKERS=<m>
EDPM_COMPUTE_VCPUS=8 EDPM_COMPUTE_RAM=24 EDPM_COMPUTE_DISK_SIZE=75 make edpm_networker
```

Note `EDPM_COMPUTE_*` variables apply to networkers too (there is no separate
`EDPM_NETWORKER_RAM`); set them again on the `edpm_networker` line if the
networkers need a different size.

The `edpm_compute`/`edpm_networker` **targets** take no sizing arguments, but
the numbers above are not the defaults: `gen-edpm-node-common.sh` falls back
to `EDPM_COMPUTE_VCPUS=2`, `EDPM_COMPUTE_RAM=4`, `EDPM_COMPUTE_DISK_SIZE=20`
unless `STANDALONE=true` (then 8/20/70). Always pass them explicitly, or the
nodes come up far too small for EDPM. Confirm what was actually built with
`virsh --connect qemu:///system dominfo edpm-compute-0`.

#### EDPM node names and access (optional, as the deployment user)

`virt-customize` sets the hostname **inside** each node
(`edpm-compute-0`, `edpm-networker-0`, ...), but nothing adds name resolution
on the hypervisor: no `/etc/hosts` entries and no DNS records are created, so
`ssh root@edpm-compute-0` fails with `Name or service not known` and only the
IPs work. The IP scheme is deterministic (computes at `192.168.122.100+`,
networkers at `192.168.122.200+`).

`virt-customize` also injects **only the ansibleee key**
(`~/install_yamls/out/edpm/ansibleee-ssh-key-id_rsa`, created by
`scripts/gen-ansibleee-ssh-key.sh`) into each node's
`/root/.ssh/authorized_keys`; the deployment user's personal key does not work
until injected. Both problems are solved at once by a user-level
`~/.ssh/config` include — no root, no `/etc/hosts`, no DNS. `ssh` resolves the
alias locally and only looks up `HostName`, which is a literal IP:

```bash
mkdir -p ~/.ssh/config.d ~/.ssh/known_hosts.d
{
    printf 'Host edpm-compute-* edpm-networker-*\n'
    printf '  User root\n'
    printf '  IdentityFile ~/install_yamls/out/edpm/ansibleee-ssh-key-id_rsa\n'
    printf '  IdentitiesOnly yes\n'
    printf '  StrictHostKeyChecking accept-new\n'
    printf '  UserKnownHostsFile ~/.ssh/known_hosts.d/edpm\n\n'
    for i in $(seq 0 $((EDPM_TOTAL_NODES-1))); do
        printf 'Host edpm-compute-%s\n  HostName 192.168.122.%s\n\n' "$i" "$((100+i))"
    done
    for i in $(seq 0 $((EDPM_TOTAL_NETWORKERS-1))); do
        printf 'Host edpm-networker-%s\n  HostName 192.168.122.%s\n\n' "$i" "$((200+i))"
    done
} > ~/.ssh/config.d/edpm
chmod 600 ~/.ssh/config.d/edpm

grep -q 'Include config.d/\*' ~/.ssh/config 2>/dev/null || \
    printf 'Include config.d/*\n' | cat - ~/.ssh/config > ~/.ssh/config.new && \
    mv ~/.ssh/config.new ~/.ssh/config
chmod 600 ~/.ssh/config   # ssh IGNORES a config that is group/world writable
```

Note the `Include` must be at the **top** of `~/.ssh/config`. Appending it
(`printf 'Include config.d/*' >> ~/.ssh/config`) places it inside whatever
`Host` block happens to be last, so none of the EDPM aliases resolve and
`ssh edpm-compute-0` still fails with `Name or service not known`.

Then these are complete commands — no `-i`, no `-l`, no IP:

```bash
ssh edpm-compute-0
scp ~/some.file edpm-compute-1:/tmp/     # scp/sftp/rsync honour the same config
```

Notes:

- Each node needs its own `HostName` stanza: `ssh_config` cannot derive an IP
  from a numeric suffix. Re-run the block after adding nodes and delete the
  stanzas of removed nodes.
- `StrictHostKeyChecking accept-new` plus a dedicated `UserKnownHostsFile`
  avoid the `REMOTE HOST IDENTIFICATION HAS CHANGED` wall after a node is
  recreated; reset it with `rm ~/.ssh/known_hosts.d/edpm`.
- Keep the alias identical to the internal hostname (`edpm-compute-1`, not
  `compute-1`) so it matches `hostname` output and shell prompts.
- `~/.ssh/config` only fixes `ssh`-family tools, for that one user. It does
  **not** fix `ping`, `curl`, `nc`, `virsh console`, `ansible` (which takes
  `ansible_host` from the inventory), other users, or anything inside a
  container/pod.
- The OpenStack-side FQDN (`edpm-compute-0.ctlplane.example.com`, seen in
  `openstack compute service list`) resolves nowhere — it is only an identity
  string for the control plane.

If you need host-wide resolution (any tool, any user), use this short
`/etc/hosts` fallback instead (as root on the hypervisor):

```bash
for i in $(seq 0 $((EDPM_TOTAL_NODES-1))); do
    echo "192.168.122.$((100+i)) edpm-compute-$i" >> /etc/hosts
done
for i in $(seq 0 $((EDPM_TOTAL_NETWORKERS-1))); do
    echo "192.168.122.$((200+i)) edpm-networker-$i" >> /etc/hosts
done
```

Re-run the matching loop after adding more nodes; stale entries from removed
nodes must be cleaned up by hand. This still does not supply the SSH user or
key — see the next section.

#### EDPM node access (ad-hoc, without the ssh config)

The EDPM nodes are reachable on the `default` libvirt network
(computes at `192.168.122.100+`, networkers at `192.168.122.200+`), but
`ssh root@<ip>` fails with `Permission denied (publickey)` by design:
`virt-customize` injects **only the ansibleee key** into each node's
`/root/.ssh/authorized_keys`. Without the `~/.ssh/config` stanza from the
previous section, pass it explicitly:

```bash
ssh -i ~/install_yamls/out/edpm/ansibleee-ssh-key-id_rsa root@192.168.122.100

# one-time: inject the host/deployment-user key for plain 'ssh root@<ip>':
ssh -i ~/install_yamls/out/edpm/ansibleee-ssh-key-id_rsa root@192.168.122.100 \
    "echo '$(cat ~/.ssh/id_rsa.pub)' >> /root/.ssh/authorized_keys"
```

Also note the control plane has no `controller-*` VMs to SSH into — the
OpenStack services run as pods inside the CRC VM (`oc get pods -n openstack`,
`oc rsh ...` to inspect them).

#### Access from your workstation (not the hypervisor)

The `~/.ssh/config` block above only works **on the hypervisor**, because
192.168.122.0/24 exists there. From a laptop the EDPM nodes need a jump
host. Copy the ansibleee key over once, then add stanzas that chain
through the hypervisor:

```bash
# on the workstation
ssh <host> 'cat ~/install_yamls/out/edpm/ansibleee-ssh-key-id_rsa' \
    > ~/.ssh/id_rsa_edpm_crc
chmod 600 ~/.ssh/id_rsa_edpm_crc

mkdir -p ~/.ssh/config.d
{
  cat <<'EOF'
Host edpm-compute-0 edpm-compute-1 edpm-compute-2 edpm-networker-0 edpm-networker-1 edpm-networker-2
  User root
  ProxyCommand ssh -o LogLevel=ERROR -W %h:%p <host>
  IdentityFile ~/.ssh/id_rsa_edpm_crc
  IdentitiesOnly yes
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null
  LogLevel ERROR

EOF
  for i in 0 1 2; do
      printf 'Host edpm-compute-%s\n  HostName 192.168.122.%s\n\n' "$i" "$((100+i))"
  done
  for i in 0 1 2; do
      printf 'Host edpm-networker-%s\n  HostName 192.168.122.%s\n\n' "$i" "$((200+i))"
  done
} > ~/.ssh/config.d/edpm
chmod 600 ~/.ssh/config.d/edpm

# Include MUST be first in the file (see the note above)
sed -i '1i Include config.d/*\n' ~/.ssh/config
chmod 600 ~/.ssh/config
```

`ProxyCommand ssh -W` is preferred over `ProxyJump` here so the
`Permanently added ... to the list of known hosts` notice from the jump
hop does not leak into every command's output. Then `ssh edpm-compute-0`
and `scp ... edpm-networker-2:/tmp/` work from the workstation.

Verify all six in one shot:

```bash
for h in edpm-compute-{0,1,2} edpm-networker-{0,1,2}; do
    printf '%-18s ' "$h"; ssh -o BatchMode=yes "$h" hostname
done
```


### Step 6: Control plane (~30-50 min)

Pick the variant that matches the operator source chosen in "Information to
request" (item 6). Do not mix them, and do not omit
`REDHAT_OPERATORS=true` on any of the three targets.

**Red Hat catalog (downstream release, e.g. RHOSO 18.0):**

```bash
cd ~/install_yamls    # repo ROOT, not devsetup
PV_NUM=100 make crc_storage          # 100 local-storage PVs for stateful services
make input                           # secrets/ConfigMaps (admin pwd, SSH keys, TLS)
export REDHAT_OPERATORS=true         # source=redhat-operators, channel=stable-v1.0
make openstack                       # OLM install of openstack-operator
make openstack_init                  # OpenStack CR: deploys all service operators
make openstack_deploy                # OpenStackControlPlane CR: deploys the services
```

**Quay index (upstream continuous `alpha`):**

```bash
cd ~/install_yamls
PV_NUM=100 make crc_storage
make input
unset REDHAT_OPERATORS               # source=openstack-operator-index, channel=alpha
make openstack
make openstack_init
make openstack_deploy
```

Export `REDHAT_OPERATORS` instead of passing it per command: `openstack_wait`
(and therefore `openstack_init`) re-runs `make openstack` by itself when no
Subscription exists, so a flag given only on the first command is not
enough to keep the source consistent.

Optionally pin the CSV so OLM cannot drift to a newer bundle. Both
variables are read straight from the environment by `scripts/gen-olm.sh`;
neither is declared in the Makefile, and the feature only exists on
install_yamls branches after commit `f2a9e8ba` (Sep 2026) — present on
`18-stable`, `main` and `18.0-fr7+`, absent on `18.0-fr1`. On an older
clone it is silently ignored:

```bash
export STARTING_CSV=openstack-operator.v1.24.0   # must exist in the catalog
export INSTALLPLAN_APPROVAL=Manual               # required, else auto-upgrades
make openstack
make openstack_approve_installplan APPROVE_CSV=openstack-operator.v1.24.0
```

Verify the source actually took effect — this single line is the ground
truth, and it should print `source=redhat-operators channel=stable-v1.0`:

```bash
oc get sub -n openstack-operators openstack-operator \
  -o jsonpath='source={.spec.source} channel={.spec.channel} csv={.status.installedCSV}{"\n"}'
```

If it prints `source=openstack-operator-index channel=alpha`, the flag was
not applied — stop and fix it before continuing. The generated subscription
is on disk and cheap to inspect:

```bash
cat ~/install_yamls/out/openstack-operators/openstack/op/subscription.yaml
cat ~/install_yamls/out/openstack-operators/openstack/op/catalogsource.yaml
```

Note `catalogsource.yaml` always carries the quay index image even for a
Red Hat install (`gen-olm.sh` writes it unconditionally). That CatalogSource
is unused by the Subscription when `source=redhat-operators`, but it does
spawn a pod pulling a large index — harmless, just wasted cycles.

Also confirm the OpenStack version that came with the CSV:

```bash
oc get csv -n openstack-operators -o json | jq -r \
  '.items[].spec.relatedImages[] | select(.name|test("neutron-server")) | .image'
# registry.redhat.io/rhoso/…   → 18.0
# quay.io/openstack-s2i-containers/… → upstream
```

Then wait for the control plane:

```bash
oc wait openstackcontrolplane openstack-galera-network-isolation -n openstack \
    --for condition=Ready --timeout=40m
```

### Step 7: EDPM dataplane deployment

Two defects block *every* `REDHAT_OPERATORS=true` deployment and must be
handled before the first `edpm_wait_deploy`. Both are covered in detail in
"Dataplane prerequisites (redhat source)" below — read that section first;
the commands here assume its patches are in place.

```bash
# computes only:
DATAPLANE_TOTAL_NODES=<n> make edpm_wait_deploy   # 30m oc wait may time out!
DATAPLANE_TOTAL_NODES=<n> make edpm_nova_discover_hosts

# with networkers — see "Networkers as external gateways" below.
# Do NOT run `make edpm_deploy_networker`: it applies a CR that fails
# validation. Run the prep target only and fix the rendered CR first.
DATAPLANE_TOTAL_NETWORKER_NODES=<m> make edpm_deploy_networker_prep
```

`DATAPLANE_TOTAL_NODES` defaults to **1**, and it is easy to deploy the
whole stack and only notice the missing nodes at the end. It can be passed
either way — as an environment prefix (`VAR=n make target`) or as a make
argument (`make target VAR=n`); both reach the generator. Validate *before*
deploying, on the kustomize-rendered output (**not** `dataplane.yaml`,
which is the pre-kustomize upstream sample and always shows a single node):

```bash
oc kustomize out/openstack/dataplane/cr \
  | grep -oE "edpm-compute-[0-9]+" | sort -u    # expect .0 .. .(n-1)
```

#### Dataplane prerequisites (redhat source)

With `REDHAT_OPERATORS=true` the control plane pulls 110 images from
`registry.redhat.io` using the cluster pull secret. The dataplane does
**not** inherit that secret, and `18-stable` carries a second, unrelated
bug that stops `nova_compute` from starting. Neither is handled by
install_yamls; both need a manual patch of the rendered CR.

**Prerequisite 1 — registry credentials (all EDPM nodes).**
`edpm_podman` writes `/root/.config/containers/auth.json` with `{}` because
`edpm_container_registry_login` defaults to `false` and
`edpm_container_registry_logins` to `{}`. Symptom: the `download-cache`
job hangs ~25 min then fails with
`Failed to pull image registry.redhat.io/rhoso/...`. install_yamls has no
variable that propagates the pull secret to the dataplane (grep
`ansibleVarsFrom` / `redhat-registry` in `scripts/` returns nothing).

```bash
# The UHC username starts with '|' — extract via FILES, not shell
# word-splitting, which silently drops it and yields an empty username.
jq -r '.auths["registry.redhat.io"].auth' ~/pull-secret.txt | base64 -d > ~/.rh-auth.txt
U=$(cut -d: -f1 ~/.rh-auth.txt); P=$(cut -d: -f2- ~/.rh-auth.txt)
jq -nc --arg u "$U" --arg p "$P" \
  '{("registry.redhat.io"): {($u): $p}}' > ~/.rh-logins.json
oc create secret generic redhat-registry -n openstack \
  --from-file edpm_container_registry_logins=~/.rh-logins.json
```

Then, in the NodeSet: append `secretRef: {name: redhat-registry}` to
`spec.nodeTemplate.ansible.ansibleVarsFrom` and set
`edpm_container_registry_login: true` in `ansibleVars`.
`gen-edpm-kustomize.sh` truncates `kustomization.yaml` (`cat <<EOF >`),
so the patch must be inserted **after** `edpm_deploy_prep` and applied
from the rendered file. Editing the file before prep, or `oc patch`ing the
live NodeSet, is silently undone by the next prep.

**Prerequisite 2 — the `ceph` bind (computes only).**
`18-stable`'s `edpm_nova` role hardcodes
`/var/lib/openstack/config/ceph:/var/lib/kolla/config_files/src/ceph:ro`
in `templates/container_defs/nova_compute.yaml.j2`, while
`tasks/configure.yml` syncs `/var/lib/openstack/nova` with `delete: true`,
deleting the `ceph` subdir the nested read-only bind needs. `nova_compute`
is left `Created` and never starts:

```
crun: mkdir `/var/lib/kolla/config_files/src/ceph`: Read-only file system
```

`main` guards this volume with `{% if ceph_config_exists %}`; `18-stable`
does not, and there is no ansible var to disable it. A one-shot `mkdir`
is not enough — the sync re-deletes it on every role run, so the dir has
to be kept alive for the duration of the nova stage:

```bash
# On the hypervisor, while the deployment runs. Computes only; networkers
# do not run nova.
for i in $(seq 1 40); do
    for ip in 192.168.122.100 192.168.122.101 192.168.122.102; do
        ssh -o BatchMode=yes -o StrictHostKeyChecking=no \
            -i ~/install_yamls/out/edpm/ansibleee-ssh-key-id_rsa \
            root@$ip 'mkdir -p /var/lib/openstack/nova/ceph' 2>/dev/null
    done
    sleep 15
done
```

If the deployment already failed at the nova stage, the recovery is the
same: create the dirs, then re-apply the deployment. A container that is
already `Up` is unaffected by the wipe, which is why the bug only shows on
first start.

### Networkers as external gateways

`edpm_deploy_networker_prep` renders a usable nodeSet only after several
fixes, and `make edpm_deploy_networker` must be replaced by a manual
apply. The defects below were confirmed on install_yamls master
(`ae805b6f`, Dec 2026) with 3 networkers.

**Defect 1 — `tlsEnabled: null`.** `edpm_deploy_networker_prep` never
exports `EDPM_TLS_ENABLED` (the compute target does, via
`DATAPLANE_TLS_ENABLED ?= true`). The generated kustomization therefore
carries `op: replace /spec/tlsEnabled value:` with an empty value, and
the rendered CR ships `tlsEnabled: null`. The CRD default is `true`, but
an explicit `null` overrides it, so the nodeSet silently deploys without
TLS while the control plane runs with TLS. Compare the rendered compute
CR (`tlsEnabled: true`) with the networker one (`tlsEnabled: null`).

**Defect 2 — network config template/tool mismatch.**
`gen-edpm-kustomize.sh` injects `edpm_network_config_tool: nmstate`
(`DATAPLANE_NETWORK_CONFIG_TOOL ?= nmstate`), but the `networker`
scenario's only `network_config_template` is the **os-net-config** format
template from `base/files/nic-config.j2` (`network_config:` /
`type: ovs_bridge`). The compute path avoids this because
`DATAPLANE_KUSTOMIZE_SCENARIO=preprovisioned` is upgraded to `nmstate`,
whose `values.yaml` carries an inline **nmstate** template
(`interfaces:` / `type: ovs-bridge`). The networker target hardcodes
`DATAPLANE_KUSTOMIZE_SCENARIO=networker` and has no equivalent upgrade,
so nmstate would be handed an os-net-config template. Fix: mirror the
compute nodeSet's `edpm_network_config_template` and bridge vars.

**Defect 3 — the raw scenario source is the wrong input.**
`out/openstack/dataplane/networker_cr/dataplane.yaml` is the *raw*
scenario (2 nodes at `192.168.122.100`/`.101`, i.e. the **compute** IPs).
Patching that file yields "node edpm-networker-N already exists in
another cluster" because those nodes belong to the compute nodeSet. Work
from the kustomize-rendered output (`oc kustomize
out/openstack/dataplane/networker_cr`), which has the correct 3 nodes at
`.200`-`.202`.

**Defect 4 — `edpm_deploy_networker` applies a stale services dir.**
It runs `oc apply -f ${OPERATOR_BASE_DIR}/${OPERATOR_NAME}-operator/config/services`,
where `OPERATOR_NAME=dataplane` but the repo is now `openstack-operator`
(dataplane-operator was merged). The symlink below makes that path
resolve, but note the apply is unnecessary — the compute deploy already
installed the services.

**Defect 5 — the deployment nodeSets are replaced, not appended.**
`edpm_deploy_networker` applies its own `OpenStackDataPlaneDeployment`
containing *only* the networker nodeSet; because `spec` is immutable the
apply fails, and a delete/recreate with just that nodeSet drops the
computes. Always recreate with **both** nodeSets.

Corrected procedure:

```bash
cd ~/install_yamls
eval $(crc oc-env)
# The prep step needs the merged-operator symlink to resolve its paths.
ln -sfn ~/install_yamls/out/operator/openstack-operator \
        ~/install_yamls/out/operator/dataplane-operator

DATAPLANE_TOTAL_NETWORKER_NODES=<m> make edpm_deploy_networker_prep

# Reference the nodeset that already deployed successfully.
oc get openstackdataplanenodeset openstack-edpm-ipam -n openstack -o yaml \
    > /tmp/compute-nodeset.yaml
oc kustomize out/openstack/dataplane/networker_cr > ~/networker-cr.yaml

python3 - <<'PY'
import yaml, copy
cav = yaml.safe_load(open("/tmp/compute-nodeset.yaml"))["spec"][
    "nodeTemplate"]["ansible"]["ansibleVars"]
docs = [d for d in yaml.safe_load_all(open("/home/ospng/networker-cr.yaml")) if d]
out = []
for d in docs:
    # Drop the os-net-config template: it cannot drive nmstate.
    if d.get("kind") == "ConfigMap" and "network_config_template" in d.get("data", {}):
        continue
    out.append(d)
for d in out:
    if d.get("kind") != "OpenStackDataPlaneNodeSet":
        continue
    spec, nt = d["spec"], d["spec"]["nodeTemplate"]["ansible"]
    av = nt["ansibleVars"]
    spec["tlsEnabled"] = True                      # Defect 1
    for k in ("edpm_network_config_template",       # Defect 2
              "edpm_network_config_hide_sensitive_logs",
              "edpm_network_config_tool",
              "neutron_physical_bridge_name",
              "ctlplane_dns_nameservers",
              "dns_search_domains",
              "edpm_selinux_mode"):
        if k in cav:
            av[k] = copy.deepcopy(cav[k])
    av["edpm_enable_chassis_gw"] = True             # external gateway role
    av["edpm_ovn_bridge_mappings"] = ["datacentre:br-ex"]
    nt["ansibleVarsFrom"] = [
        e for e in nt.get("ansibleVarsFrom", [])
        if e.get("configMapRef", {}).get("name") != "network-config-template-ipam-networker"
    ]
yaml.safe_dump_all(out, open("/home/ospng/networker-fixed.yaml", "w"),
                   default_flow_style=False)
PY

# Apply only the configmaps + nodeset, NOT the deployment document.
python3 - <<'PY'
import yaml
docs = [d for d in yaml.safe_load_all(open("/home/ospng/networker-fixed.yaml")) if d]
keep = [d for d in docs if d["kind"] != "OpenStackDataPlaneDeployment"]
yaml.safe_dump_all(keep, open("/home/ospng/networker-nodeset-only.yaml", "w"),
                   default_flow_style=False)
PY
oc apply -f ~/networker-nodeset-only.yaml

# Recreate the deployment with BOTH nodeSets (Defect 5).
oc annotate openstackdataplanedeployment edpm-deployment -n openstack \
    dataplane.openstack.org/confirm-delete=true --overwrite 2>/dev/null || true
oc delete openstackdataplanedeployment edpm-deployment -n openstack \
    --ignore-not-found --timeout=10m
oc wait --for=delete openstackdataplanedeployment/edpm-deployment \
    -n openstack --timeout=10m 2>/dev/null || true

cat <<EOF | oc apply -f -
apiVersion: dataplane.openstack.org/v1beta1
kind: OpenStackDataPlaneDeployment
metadata:
  name: edpm-deployment
  namespace: openstack
spec:
  nodeSets:
  - openstack-edpm-ipam
  - openstack-edpm-ipam-networker
EOF

# The redeploy re-runs BOTH nodeSets (~30-40 min for 3+3), not just the
# networkers. Wait for both, then discover the hosts.
oc wait openstackdataplanenodeset openstack-edpm-ipam -n openstack \
    --for condition=Ready --timeout=60m
oc wait openstackdataplanenodeset openstack-edpm-ipam-networker -n openstack \
    --for condition=Ready --timeout=60m
make edpm_nova_discover_hosts
```

Verify the gateway role actually landed. Per networker, `ovs-vsctl get
Open_vSwitch . external_ids` must show `ovn-cms-options=enable-chassis-as-gw`
and `ovn-bridge-mappings="datacentre:br-ex"`. In the OVN NB DB the
router's `HA_Chassis_Group` must contain only networker (and `crc`)
chassis — computes have an empty `ovn-cms-options` and are excluded:

```bash
oc rsh -n openstack ovsdbserver-nb-0 sh -c \
  'ovn-nbctl --db=unix:/etc/ovn/ovnnb_db.sock list HA_Chassis'
oc rsh -n openstack ovsdbserver-sb-0 sh -c \
  'ovn-sbctl --db=unix:/etc/ovn/ovnsb_db.sock --columns=name,hostname,other_config list Chassis'
```

Note `ovn-nbctl`/`ovn-sbctl` do not read the cluster connection from the
environment inside the pods; pass `--db=unix:/etc/ovn/ovnnb_db.sock`
(NB) or `.../ovnsb_db.sock` (SB) explicitly, and note the SB socket
lives in the `ovsdbserver-sb-0` pod, not the NB one.

### Step 8: Verification

```bash
oc get openstackcontrolplane -n openstack                     # STATUS True
oc get openstackdataplanenodeset -n openstack                 # all True
oc rsh -n openstack openstackclient openstack compute service list \
    -c Host -c Binary -c Status -c State -f value
oc rsh -n openstack openstackclient openstack network agent list \
    -c Binary -c Host -c Alive -f value
# networkers run ovn-controller but NOT neutron-ovn-agent/nova-compute — that is correct
```

The `openstackclient` resource is a **pod**, not a deployment. `oc exec -n
openstack deploy/openstackclient` fails with `deployments.apps
"openstackclient" not found`; use `oc rsh -n openstack openstackclient`.
`openstack hypervisor list` is the quickest check that all computes
registered.

To prove the external gateway actually forwards, create a provider
network on the networkers' `br-ex` physical network (`datacentre`), a
tenant network, and a router with an external gateway — then ping the
floating IP from the hypervisor. A reply with `ttl=63` confirms the
packet crossed the router on a networker:

```bash
OSC() { oc rsh -n openstack openstackclient "$@"; }
OSC openstack network create public --external \
    --provider-network-type flat --provider-physical-network datacentre
OSC openstack subnet create public-subnet --network public \
    --subnet-range 192.168.122.0/24 --gateway 192.168.122.1 --no-dhcp \
    --allocation-pool start=192.168.122.150,end=192.168.122.180
OSC openstack network create demo-net
OSC openstack subnet create demo-subnet --network demo-net \
    --subnet-range 10.0.0.0/24 --gateway 10.0.0.1
OSC openstack router create demo-router
OSC openstack router add subnet demo-router demo-subnet
OSC openstack router set demo-router --external-gateway public
# boot a CirrOS VM on demo-net, attach a floating IP, then:
ping -c3 <floating-ip>
```

Do not rely on `virsh net-dhcp-leases default` for node IPs: EDPM nodes
get their ctlplane address from nmstate inside the guest, so libvirt
reports unrelated dynamic leases. Read the addresses off the nodes
(`ip -4 -br a show br-ex`) or trust the deterministic scheme.

### Step 9: Print the handover summary

Always finish a deployment by printing this to the user. It answers the
three questions that actually come up next — what was built, how to log
in, and how to reach each node — and it is far cheaper to capture now
than to reconstruct hours later from a shell history. Run it as the
deployment user on the hypervisor.

**Versions and branches.** Every value below comes from a live read, not
from what was requested, so it also acts as a check that the requested
source actually took effect:

```bash
cd ~/install_yamls
eval $(crc oc-env)

echo "install_yamls : $(git rev-parse --abbrev-ref HEAD) @ $(git rev-parse --short HEAD)"
echo "crc binary    : $(crc version | awk -F': ' '/^CRC version/{print $2}')"
echo "ocp / oc      : $(oc get clusterversion version -o jsonpath='{.status.desired.version}') / $(oc version --client | awk '/Client Version/{print $3}')"
echo "operator      : $(oc get sub -n openstack-operators openstack-operator \
    -o jsonpath='{.spec.source}/{.spec.channel} -> {.status.installedCSV}')"
echo "openstack ver : $(oc get openstackversion -n openstack \
    -o jsonpath='{.items[0].status.deployedVersion}')"
echo "openstack pkg : $(oc rsh -n openstack -c neutron-api deploy/neutron \
    rpm -q openstack-neutron < /dev/null | sed 's/\.el9ost.*//')"
```

Note the `< /dev/null` on the `oc rsh` line: **`oc rsh` reads stdin**, so
in a script it swallows every line that follows it and the block silently
stops there. Redirect stdin for any non-interactive `oc rsh`, and run the
block from a directory the remote user can stat — from some cwds `oc`
prints `error: stat .: permission denied` while still returning the
correct output.

Expected on a Red Hat install: `18-stable`, CRC 2.63.x, OCP 4.22.7,
`redhat-operators/stable-v1.0 -> openstack-operator.v1.24.0`, and an
OpenStack release of `18.0.24-*` with an
`openstack-neutron-22.2.2-18.0.*` package. If the operator line shows
`openstack-operator-index/alpha`, the wrong source was deployed — see
"Selecting the operator source".

The `openstack ver` line is the authoritative release: it reads
`status.deployedVersion` from the `OpenStackVersion` CR, which is what the
operator actually converged to. It reports the *downstream* build string
(`18.0.24-20261119.152027`), not an upstream codename, so quote it as-is
rather than translating it. The neutron RPM is kept as a second, independent
signal — if the two disagree, the control plane is mid-upgrade.

Two gotchas in the package query: the neutron pod is `deploy/neutron`
(not `neutron-api`) and it has containers `neutron-api` and
`neutron-httpd` — both carry the RPM, but `-c` is required or the rsh
fails with `container neutron-server is not valid`. `rpm -q` on the
`openstackclient` pod does not work: that pod has no OpenStack RPMs.

**OpenStack API access.** Neither `clouds.yaml` nor an openrc exists on
the host, and the cluster has no clouds secret. Credentials live inside
the `openstackclient` pod, which is a **pod** (not a deployment):

```bash
oc rsh -n openstack openstackclient openstack service list     # works as-is
oc rsh -n openstack openstackclient cat ~/cloudrc              # OS_* variables
# or source it for an interactive shell:
oc rsh -n openstack openstackclient
. ~/cloudrc && openstack endpoint list
```

`~/cloudrc` inside that pod holds `OS_AUTH_URL=https://keystone-public-openstack.apps-crc.testing`,
`OS_USERNAME=admin` and the admin password; `~/.config/openstack/clouds.yaml`
is also there. Do not copy the password into a transcript — reference the
file.

**CRC VM access.** The VM is `core@192.168.130.11` on the `crc` libvirt
network, reachable with the key CRC generates at deploy time. There is no
`crc ssh` subcommand (`crc ssh` errors with `unknown command "ssh"`):

```bash
ssh -i ~/.crc/machines/crc/id_ed25519 core@192.168.130.11
```

`crc ip` prints `192.168.130.11`, and `crc_attach_default_interface` also
puts `192.168.122.10` on the VM's `enp6s0`. Note `crc status` and
`crc console --credentials` can fail with a missing
`~/.crc/sockets/crc-http.sock` on a perfectly healthy cluster (the crc
daemon is not running); `oc` and `ssh` are unaffected.

**EDPM node access.** Computes are `192.168.122.100+`, networkers
`192.168.122.200+`. Use the ansibleee key — it is the only one injected
into the nodes' `authorized_keys`:

```bash
KEY=~/install_yamls/out/edpm/ansibleee-ssh-key-id_rsa
ssh -i $KEY root@192.168.122.100    # edpm-compute-0
ssh -i $KEY root@192.168.122.200    # edpm-networker-0
```

For name-based access (`ssh edpm-compute-0`), install the `~/.ssh/config`
stanza from "EDPM node names and access"; from a workstation outside the
hypervisor, use the `ProxyCommand` form in "Access from your workstation".
Print the concrete list rather than a pattern:

```bash
for i in $(seq 0 $((EDPM_TOTAL_NODES-1)));     do echo "edpm-compute-$i   192.168.122.$((100+i))"; done
for i in $(seq 0 $((EDPM_TOTAL_NETWORKERS-1))); do echo "edpm-networker-$i 192.168.122.$((200+i))"; done
```

**OC login.** The kubeadmin password is generated per deployment; read it,
never assume it. `crc console --credentials` is unreliable (see above):

```bash
KPWD=$(cat ~/.crc/machines/crc/kubeadmin-password)
oc login -u kubeadmin -p "$KPWD" https://api.crc.testing:6443
oc whoami --show-console      # console-openshift-console.apps-crc.testing
```

The same password is in `~/install_yamls/.secrets.env` as
`KUBEADMIN_PWD`. When running commands non-interactively (`ssh host 'cmd'`,
Makefile recipes), set `KUBECONFIG=~/.crc/machines/crc/kubeconfig` and
`eval $(crc oc-env)` inside that shell, or `oc` fails with
`the server has asked for the client to provide credentials`.

Finish by reporting the summary plus the canonical access commands, and
confirm the cluster is healthy in the same breath (`oc get
openstackcontrolplane -n openstack` → `True`, both nodeSets `Ready`).

## Teardown

Destructive and irreversible. Verified end-to-end on RHEL 9.4.

Run as the deployment user on the target host. Two environment settings are
mandatory for the steps below and are the cause of silent failures if
omitted:

```bash
# 1. oc must be on PATH: the devsetup node-cleanup scripts call bare `oc`
#    and otherwise fail *silently*, leaving stale agents/nova services.
#    Path is ~/bin/crc, NOT ~/.crc/bin — `which crc` must resolve first.
eval $(crc oc-env)
# 2. virsh must target the system URI: install_yamls creates the domains as
#    root under qemu:///system, so a plain `virsh list` shows nothing.
export VIRSH_DEFAULT_CONNECT_URI=qemu:///system
```

Pre-flight: confirm there is something to tear down. If `virsh list --all`
is empty and `~/.crc/machines/crc/*.qcow2` does not exist, the environment is
already gone — skip to the residue checks below (steps are idempotent, so
re-running is harmless but pointless).

Order matters: the dataplane deployment must go before its nodeSets, and the
EDPM VMs before CRC.

The upstream `make` targets do NOT handle five things — see the notes after
the steps: networker nodeSets, node counts defaulting to 1, the
`confirm-delete` annotation, the ineffective agent purge, and — the most
damaging one — orphaned StatefulSets if the namespace is not deleted before
the operator.

### Step 1: Undeploy the dataplane (deployment, then nodeSets)

Each command is tolerant of already-missing objects, so this step is safe to
re-run on a partially torn-down environment.

```bash
cd ~/install_yamls
# A *running* deployment is protected by an admission webhook; annotate first.
# --ignore-not-found / 2>/dev/null make both calls no-ops if it is already gone.
oc annotate openstackdataplanedeployment edpm-deployment -n openstack \
    dataplane.openstack.org/confirm-delete=true --overwrite 2>/dev/null || true
oc delete openstackdataplanedeployment edpm-deployment -n openstack \
    --ignore-not-found --timeout=10m
oc wait --for=delete openstackdataplanedeployment/edpm-deployment \
    -n openstack --timeout=10m 2>/dev/null || true

make edpm_deploy_cleanup        # removes computes only (networkers: see below)
oc delete openstackdataplanenodeset openstack-edpm-ipam-networker \
    -n openstack --ignore-not-found
```

### Step 2: Destroy the EDPM VMs (counts are mandatory)

Set the counts to match the topology you deployed; they are **not detected**
and default to 1 each. Use the numbers from the deployment, e.g. the
`EDPM_TOTAL_NODES` / `EDPM_TOTAL_NETWORKERS` you passed to `make
edpm_compute` / `make edpm_networker`:

```bash
cd ~/install_yamls/devsetup
EDPM_TOTAL_NODES=<computes> make edpm_compute_cleanup
EDPM_TOTAL_NETWORKERS=<networkers> make edpm_networker_cleanup
virsh list --all                # only crc should remain (qemu:///system!)
```

Example for a 2-compute / 2-networker topology:

```bash
EDPM_TOTAL_NODES=2 make edpm_compute_cleanup
EDPM_TOTAL_NETWORKERS=2 make edpm_networker_cleanup
```

The scripts print `error: Storage volume 'vda' ... is not managed by libvirt`
for each node — benign; the qcow2 is removed by the script itself.

### Step 3: Purge the stale EDPM agents (REQUIRED)

`edpm_deploy_cleanup` in Step 1 deletes the network agents *before* the VMs
die, so the still-running `ovn-controller`s simply re-register and you are
left with dead agent rows that break the next deployment. Purge after the VMs
are gone:

```bash
# network agents (compute + networker, both ovn-controller and neutron-ovn-agent)
AGENTS=$(oc rsh openstackclient bash -c \
  "openstack network agent list -f value -c ID -c Host \
   | grep -E 'edpm-(compute|networker)-' | awk '{print \$1}' | xargs echo -n")
[ -n "$AGENTS" ] && oc rsh openstackclient bash -c "openstack network agent delete $AGENTS"

# nova-compute services left in 'down' state
SVCS=$(oc rsh openstackclient bash -c \
  "openstack compute service list -f value -c ID -c Host --service nova-compute \
   | grep -E 'edpm-' | awk '{print \$1}' | xargs echo -n")
[ -n "$SVCS" ] && oc rsh openstackclient bash -c "openstack compute service delete $SVCS"

# expect: only `crc` ovn-controller and the 3 control-plane nova services remain
oc rsh openstackclient openstack network agent list -c Binary -c Host -c Alive -f value
oc rsh openstackclient openstack compute service list -c Host -c Binary -f value
```

### Step 4: Undeploy the control plane services

```bash
cd ~/install_yamls
make openstack_deploy_cleanup   # removes service instances, keeps the operator
```

### Step 5: Delete the openstack namespace BEFORE the operator

**This ordering is mandatory.** `make openstack_cleanup` deletes the
openstack-operator first; the child StatefulSets it owned (galera, memcached,
nova-*, ceilometer, ...) are then orphaned and keep recreating their pods.
`make crc_storage_cleanup` then blocks forever on a PVC held by a pod that
can no longer be deleted (PVC stuck `Terminating`).

Use the upstream `namespace_cleanup` target — it deletes the keystone and
mariadb operators, removes the `openstack` project (and with it every child
StatefulSet/Pod/PVC), and cleans `out/openstack` so a redeploy regenerates
it. `NAMESPACE` defaults to `openstack`:

```bash
cd ~/install_yamls
make namespace_cleanup
# wait until it is actually gone before touching the operator/storage
until ! oc get project openstack &>/dev/null; do sleep 5; done
```

If it hangs, a service was still reconciling; check for a StatefulSet still
owning pods (`oc get sts -n openstack`) and re-run. Do **not** try to fix it
by force-deleting individual pods — the owner recreates them.

### Step 6: Optional — remove operator + storage PVs

Now safe, because nothing is referencing the PVs any more.

```bash
make openstack_cleanup          # OLM subscription/CSV/catalogsource
make crc_storage_cleanup        # the 100 local-storage PVs
```

`crc_storage_cleanup` is near-instant when the PVs were already released. If
it still hangs, the namespace was not fully removed — go back to Step 5. If
it exits non-zero, verify no PVs are left:
`oc get pv -l provisioned-by=crc-devsetup` should be empty.

### Step 7: Destroy CRC

```bash
cd ~/install_yamls/devsetup
make crc_cleanup                # deletes CRC VM, keeps bundle cache (fast redeploy)
# make crc_scrub                # also wipes ~/.crc and the crc binary
```

`make crc_cleanup` ends by running `make -C .. secrets_clean`, which prints
`error: Missing or incomplete configuration info` twice — harmless, the
kubeconfig is already gone by then. The target still exits 0.

### Step 8: Verify

```bash
virsh list --all                    # empty (needs qemu:///system, see above)
ls ~/install_yamls/.secrets.env     # gone

# NOTE: `crc status` prints "does not seem to be setup correctly" even on a
# SUCCESSFUL teardown — CRC keeps its cache. Do not rely on its wording;
# check for the actual VM artifacts instead:
ls ~/.crc/machines/crc/*.qcow2      # expect: no such file
virsh --connect qemu:///system list --name   # expect: no output
ls -d ~/install_yamls/out/openstack # expect: no such file (namespace_cleanup)
```

Drop the leftover DHCP reservation so the next `crc_attach_default_interface`
does not error (each deploy re-adds it, so this is safe to run even if you are
about to redeploy):

```bash
virsh --connect qemu:///system net-update default delete ip-dhcp-host \
  "<host mac='52:54:00:11:11:10' ip='192.168.122.10'/>" --config --live
```

Optional cleanup of the ~27 GB CRC bundle cache (skips the fast redeploy):

```bash
cd ~/install_yamls/devsetup && make crc_scrub
```

Expected wall-clock ~5-10 min measured end-to-end (namespace deletion and
CRC destroy dominate); a multi-node topology with large disks may take
longer.

Teardown gotchas:

- **Residue a "clean" teardown leaves behind.** Even when steps 1-8 pass,
  these survive and bite the next deployment: the libvirt `default` network
  keeps the DHCP reservation for `52:54:00:11:11:10` / `192.168.122.10`
  (causes `crc_attach_default_interface` to error on redeploy — see Step 4),
  a stale but inert `~/.kube/config` with `clusters: null` remains,
  `~/install_yamls/out/edpm/*.xml` keeps old node definitions, and `~/.crc`
  keeps the ~27 GB bundle cache. `make namespace_cleanup` (Step 5) removes
  `out/openstack`; the rest are harmless but worth knowing.
- **Step 5 ordering is the big one.** Running `openstack_cleanup` before
  deleting the `openstack` namespace orphans the service StatefulSets. The
  symptom is `crc_storage_cleanup` hanging on
  `oc delete pvc/mysql-db-openstack-galera-0` while `openstack-galera-0` is
  `Running` — and force-deleting the pod just makes the orphaned StatefulSet
  recreate it. Use `make namespace_cleanup`; do not chase individual pods.
- **Two mandatory env settings.** Without `eval $(crc oc-env)` the devsetup
  cleanup scripts call a nonexistent `oc` and fail *silently* (no non-zero
  exit), leaving stale agents and nova services. Without
  `VIRSH_DEFAULT_CONNECT_URI=qemu:///system`, `virsh list` reports an empty
  list even though CRC and the EDPM nodes are running — this makes a broken
  teardown look successful.
- **Never `pkill -f` cleanup scripts.** `crc_storage_cleanup` runs inside the
  same shell as the rest of the teardown; killing it lets the script proceed
  to `crc_cleanup`, which destroys CRC (and the `oc` endpoint) out from under
  any later step. Fix the ordering instead.
- **`edpm_deploy_cleanup` ignores networkers.** It only applies
  `out/openstack/dataplane/cr` (the compute nodeSet). The networker nodeSet
  lives in a separate `out/openstack/dataplane/networker_cr` and survives —
  delete `openstack-edpm-ipam-networker` explicitly (Step 1).
- **Node counts default to 1.** `devsetup/Makefile` sets
  `EDPM_TOTAL_NODES ?= 1` / `EDPM_TOTAL_NETWORKERS ?= 1`. Without the explicit
  counts in Step 2, cleanup removes only node `-0` and leaks the rest (both
  VM and qcow2).
- **The agent purge is in the wrong place upstream.** `edpm_deploy_cleanup` →
  `scripts/cleanup-edpm_deploy.sh` greps only `edpm-compute-` and runs before
  the VMs are destroyed, so live agents re-register and networkers are never
  matched. Step 3 is the fix.
- **`confirm-delete` annotation.** Deleting a deployment that is still
  running is rejected with "deletion of a running deployment not allowed".
  Set the annotation before `oc delete`.
- **NodeSets cannot be deleted while a deployment references them** — hence
  the deployment-first ordering.

## Troubleshooting

- **`oc: command not found` in make steps** — `eval $(crc oc-env)` was not run
  in that shell. It is required for every make that shells out to oc. Note the
  crc binary is at `~/bin/crc` (not `~/.crc/bin`), and `oc-env` reports the oc
  path as `~/.crc/bin/oc`. Affected targets include `edpm_compute` and
  `edpm_networker` (via `gen-ansibleee-ssh-key.sh`) — these fail with a bare
  `make: *** Error 127` rather than this message, because the missing `oc`
  call is inside a helper script.
  `oc-env` itself is fine: it prepends the *directory* `~/.crc/bin/oc`, which
  contains an `oc` symlink, so `command -v oc` resolves to
  `~/.crc/bin/oc/oc`. Do not "fix" it by creating your own `~/bin/oc` wrapper
  — that only masks the real problem, which is that a non-login shell
  (`ssh host 'cmd'`, `bash -s`, a Makefile recipe) never evaluated it. Export
  it explicitly at the top of any such script, and pass `KUBECONFIG` too, or
  oc falls back to `~/.kube/config` and fails with
  `the server has asked for the client to provide credentials`.
- **catalog pods `ImagePullBackOff` in openshift-marketplace / `make openstack`
  stuck at `validate_marketplace`** — invalid `registry.redhat.io` credentials
  in the pull secret. Fix the file, then update the cluster secret and restart
  catalog pods (kubelet picks up the new secret within ~2-3 min):
  ```bash
  oc set data secret/pull-secret -n openshift-config --from-file=.dockerconfigjson=$HOME/pull-secret.txt
  oc delete pod -n openshift-marketplace --all
  ```

- **`make openstack` installed the wrong operator version** (e.g.
  `openstack-operator.v19.0.0` when 18.0 was requested, or `v0.8.0` after
  cloning an `18-stable` branch) — the operator source was not applied.
  `REDHAT_OPERATORS` was unset, so `gen-olm.sh` fell back to
  `channel=alpha` + `source=openstack-operator-index`. Cloning a release
  branch alone does not change this. Diagnose and fix:
  ```bash
  # what was actually deployed
  oc get sub -n openstack-operators openstack-operator \
    -o jsonpath='source={.spec.source} channel={.spec.channel} csv={.status.installedCSV}{"\n"}'
  # what the Makefile resolves to
  cd ~/install_yamls && make -s -f /tmp/probe.mk probe REDHAT_OPERATORS=true
  # re-apply with the source exported (not as a one-off flag)
  export REDHAT_OPERATORS=true && make openstack && make openstack_init
  ```
  Never rely on install_yamls' `OPENSTACK_K8S_TAG` / `OPENSTACK_IMG` to
  pick an operator version: those only set the CatalogSource image, which
  the Subscription ignores when `source=redhat-operators`. The
  `18-stable-latest` and `18.0-fr7-latest` quay index tags contain only
  `v0.8.0` / `v0.7.0` bundles.

- **`skopeo list-tags` fails with
  `reading JSON file "/run/containers/<uid>/auth.json": permission denied`**
  — not a registry problem. `/run/containers` is root-owned with mode `0700`,
  so a non-root user cannot traverse it. Point skopeo at an auth file you own:
  `REGISTRY_AUTH_FILE=$HOME/pull-secret.txt skopeo list-tags docker://...`
  (or set `XDG_RUNTIME_DIR=/run/user/$(id -u)`).

- **`STARTING_CSV` / `INSTALLPLAN_APPROVAL` appear to do nothing** — they are
  not Makefile variables; `scripts/gen-olm.sh` reads them from the
  environment, and the feature only exists after install_yamls commit
  `f2a9e8ba` (Sep 2026). On older clones (e.g. `18.0-fr1`) they are silently
  ignored. Confirm with
  `grep -c STARTING_CSV ~/install_yamls/scripts/gen-olm.sh` (0 = absent).
- **`make edpm_wait_deploy` times out after 30m** — normal with >= 3 nodes
  (full ansible run takes 35-45 min). The deployment continues in background;
  recover with:
  `oc wait openstackdataplanenodeset openstack-edpm-ipam -n openstack --for condition=Ready --timeout=40m`
  then run `make edpm_nova_discover_hosts`.
- **`download-cache` job hangs ~25 min then fails with
  `Failed to pull image registry.redhat.io/rhoso/...`** — the EDPM nodes have
  no registry credentials. This affects every `REDHAT_OPERATORS=true`
  deployment; full diagnosis and fix in
  "Dataplane prerequisites (redhat source)" under Step 7. Confirm on a node:
  `ssh root@192.168.122.100 'podman pull registry.redhat.io/rhoso/openstack-ovn-controller-rhel9:latest'`
  → `unauthorized: Please login to the Red Hat Registry`.

- **`nova_compute` container is `Created` but never starts; nova job fails
  with "Service nova_compute has not started yet"** — upstream `18-stable`
  bug in `edpm_nova`: the hardcoded `ceph` bind versus the
  `synchronize delete: true` that removes the dir it needs. Full diagnosis
  and workaround in "Dataplane prerequisites (redhat source)" under Step 7.
  Quick check on a compute:
  ```bash
  ssh root@192.168.122.100 'podman inspect nova_compute --format "{{.State.Error}}"'
  # crun: mkdir `/var/lib/kolla/config_files/src/ceph`: Read-only file system
  ```

- **`edpm_deploy_networker`: "path out/operator/dataplane-operator/config/services
  does not exist"** — install_yamls bug (dataplane-operator merged into
  openstack-operator). Symlink workaround in Step 7.
- **Networker nodeSet rejected: "node edpm-networker-N already exists in
  another cluster"** — you patched the raw scenario
  (`out/openstack/dataplane/networker_cr/dataplane.yaml`), whose nodes are
  the *compute* IPs (192.168.122.100/.101). Patch the kustomize-rendered
  output (`oc kustomize out/openstack/dataplane/networker_cr`) instead; it
  carries the real `.200`-`.202` addresses. See "Networkers as external
  gateways".
- **Networker nodeSet deploys with TLS off while the control plane has TLS
  on** — `edpm_deploy_networker_prep` never exports `EDPM_TLS_ENABLED`, so
  the rendered CR has `tlsEnabled: null`, which overrides the CRD default
  of `true`. See "Networkers as external gateways".
- **Networker bootstrap fails:
  `[Errno 2] No such file or directory: b'/usr/sbin/vgimportdevices'`** —
  the networker scenario's service list omits `redhat`, so LVM2 is never
  installed. Use the compute service list minus the compute-only entries:
  ```
  repo-setup, redhat, bootstrap, download-cache, configure-network,
  validate-network, install-os, configure-os, ssh-known-hosts, run-os,
  reboot-os, install-certs, ovn
  ```
  Do **not** add `telemetry` to a networker: `ceilometer_agent_compute` is a
  compute service and the job fails with `Failed containers:
  ceilometer_agent_compute`. Likewise keep `libvirt` / `nova` off networkers
  (so the `ceph` bind bug above is compute-only).
- **Networker `configure-network` fails:
  `'neutron_physical_bridge_name' is undefined`** — the networker NodeSet
  needs *both* configmaps that the compute NodeSet consumes:
  ```yaml
  ansibleVarsFrom:
  - configMapRef: {name: network-config-template-ipam}
    prefix: edpm_
  - configMapRef: {name: neutron-edpm-ipam}
    prefix: neutron_
  - secretRef: {name: redhat-registry}
  ```
  `network-config-template-ipam` alone is not enough.
- **Networker NodeSet rejected: only `spec.networks[0]` may carry
  `fixedIP`** — copying the scenario's node template and stamping every
  network with the ctlplane address fails with
  `address not in IP address prefix (CIDR) 172.17.0.0/24`. Only the
  `ctlplane` entry carries a `fixedIP`; `internalapi`, `storage` and
  `tenant` keep just `name` + `subnetName` and are addressed via the IPAM
  IPSet.
- **`oc exec deploy/openstackclient ...` → "deployments.apps
  \"openstackclient\" not found"** — `openstackclient` is a pod. Use
  `oc rsh -n openstack openstackclient <cmd>`.
- **A script using `oc rsh` stops halfway through with no error** — `oc rsh`
  consumes stdin, so it eats the rest of the script. Add `< /dev/null`
  whenever the rsh is non-interactive. A related cosmetic error,
  `error: stat .: permission denied`, appears when the current directory is
  not stat-able by the remote process; the command still succeeds.
- **`crc status` / `crc console --credentials` fail with "crc does not seem
  to be setup correctly" or a missing
  `~/.crc/sockets/crc-http.sock`** — happens on a perfectly healthy
  deployment (the `crc` daemon socket is not running), exactly like the
  teardown wording noted below. Read the kubeadmin password from
  `~/install_yamls/.secrets.env` (`KUBEADMIN_PWD`) or
  `~/.crc/machines/crc/kubeadmin-password` instead; `oc` keeps working via
  `eval $(crc oc-env)`.
- **`OpenStackDataPlaneDeployment Spec is immutable`** — delete and recreate
  the deployment CR with the full nodeSets list (Step 7).
- **`deletion of a running deployment not allowed`** — newer dataplane-operator
  webhooks reject deleting a deployment that has not finished. Set the
  annotation first:
  `oc annotate openstackdataplanedeployment edpm-deployment -n openstack dataplane.openstack.org/confirm-delete=true --overwrite`
  then `oc delete`. Same annotation is needed for the re-creation workaround
  above whenever the previous deployment is still running.
- **PlacementAPI "internal endpoint not found" during openstack_deploy** —
  transient while Keystone rolls out; re-check with `oc wait` as above.
- **`crc_storage_cleanup` hangs on a `mysql-db-*-galera-0` PVC, pod stuck
  `Running`** — `openstack_cleanup` ran before the `openstack` namespace was
  deleted, orphaning the service StatefulSets, which keep recreating the pod
  and holding the PVC in `Terminating`. Force-deleting the pod does not help
  (the StatefulSet recreates it). Fix: `oc delete namespace openstack
  --timeout=600s` and wait for it to disappear, *then* run the operator and
  storage cleanup. Do not `pkill` the cleanup script — the rest of the
  teardown continues and destroys CRC under you.
- **`virsh list --all` shows an empty list although VMs are running** — the
  domains live under `qemu:///system` (install_yamls runs virsh via sudo);
  a plain user session connects to `qemu:///session`. Always use
  `export VIRSH_DEFAULT_CONNECT_URI=qemu:///system` or
  `virsh --connect qemu:///system list --all`. Missing this makes a broken
  teardown look successful.
- **devsetup cleanup scripts fail silently** — `edpm_compute_cleanup` /
  `edpm_networker_cleanup` / `edpm-node-cleanup.sh` shell out to bare `oc`.
  If `eval $(crc oc-env)` was not run they print `oc: command not
  found` deep in the output, skip deleting the stale OVN chassis and nova
  services, and still exit 0.
- **ospng can't self-SSH from host** — not needed; install_yamls runs virsh
  via sudo and ansible via in-cluster EE pods.

## Environment facts

- OSCP name created by install_yamls: `openstack-galera-network-isolation`
- NodeSet names: `openstack-edpm-ipam` (computes),
  `openstack-edpm-ipam-networker` (networkers)
- EDPM IPs: computes 192.168.122.100+, networkers 192.168.122.200+
- Teardown: see the **Teardown** section above (ordered; the old one-line
  `make ..._cleanup` list left networker nodeSets and VMs behind)
- Physical network name on the EDPM `br-ex` bridge: `datacentre`
  (`edpm_ovn_bridge_mappings: ["datacentre:br-ex"]` — the `edpm_ovn`
  role default). A provider network created with
  `--provider-physical-network datacentre` therefore lands on the
  networkers' uplink.
- CRC's own VM address is `192.168.130.11` on the `crc` libvirt network.
  The `default` interface attached by `crc_attach_default_interface`
  adds `192.168.122.10` enp6s0 inside the guest; `crc ip` and
  `virsh domifaddr crc` keep reporting only `.130.11`, which is correct.
- Verified reference topology (Dec 2026, install_yamls `ae805b6f`,
  CRC 4.22.7, openstack-operator 19.0.0, host 112 vCPU / 250 GB):
  CRC 16 vCPU / 64 GB / 200 GB, 3 computes + 3 networkers at
  8 vCPU / 24 GB / 75 GB. Wall clock: CRC ~25 min (6.2 GB bundle +
  boot), control plane ~50 min, computes ~30 min, networkers ~30 min,
  and ~35 min more because adding the networkers re-runs the compute
  nodeSet. Budget ~2.5 h end to end. That run used the default source
  (quay `alpha`) and therefore landed on openstack-operator 19.0.0; a
  Red Hat install yields `v1.24.0` / 18.0.x instead.

