---
name: rhoso-code
description: >-
  Mount local code into a RHOSO 18.0 pod via NFS and extraMounts to test
  live code changes. Use when the user asks to test code in RHOSO, mount
  code into an OpenStack pod, create an NFS share for a service, or debug
  live OpenStack code on OpenShift.
---

# RHOSO Code Testing

Mount a local code directory into an OpenStack service pod running in a
RHOSO 18.0 environment so that code changes can be tested live.

Based on the [upstream dev-docs guide](https://github.com/openstack-k8s-operators/dev-docs/blob/main/testing_openstack_code_changes_with_operators.md).

## Prerequisites

- Follow the `rhoso-access` subskill ([rhoso-access/SKILL.md](../rhoso-access/SKILL.md),
  sibling directory of this skill) to access the RHOSO controller and
  log into OpenShift (`oc login`).
- The code directory to mount must exist on the controller (or on a
  host reachable via NFS from all OCP nodes), either already checked
  out or cloned in [Step 1](#step-1-get-the-code-onto-the-nfs-server).

## Variables

Collect these from the user before proceeding. The code location —
`CODE_PATH` for an existing checkout, or `REPO_URL` (+ `CODE_DIR`) for a
clone — is **mandatory** and is obtained by asking in
[Step 1](#step-1-get-the-code-onto-the-nfs-server); never guess it.

| Variable | Example | Description |
|----------|---------|-------------|
| `SERVICE` | `neutron` | OpenStack service name |
| `CODE_PATH` | `/home/zuul/neutron/neutron` | Path to the code directory on the NFS server (existing checkout or clone target) |
| `REPO_URL` | `https://opendev.org/openstack/neutron` | Git repository to clone when no checkout exists (asked for, never guessed) |
| `REPO_REF` | `master`, `stable/2024.2`, or a Gerrit ref | Branch, tag or commit to check out; defaults to the remote default branch |
| `CODE_DIR` | `/home/zuul` | Directory on the NFS server where the repository is cloned; defaults to the account's home, e.g. `/home/zuul` or `/home/ospng` |
| `REPO_SUBDIR` | `neutron` (empty for flat trees) | Subdirectory of the clone that is mounted into the pod; empty means the repository root |
| `NFS_SERVER` | `192.168.122.1` | IP of the NFS server (reachable from all OCP nodes) |
| `NFS_SUBNET` | `192.168.122.0/24` | Subnet allowed to access the NFS share |
| `MOUNT_PATH` | `/usr/lib/python3.9/site-packages/neutron` | Target path inside the pod |
| `OSCP_NAME` | (from `oc get openstackcontrolplane -n openstack`) | Name of the OSCP CR |

## Step 1: Get the Code onto the NFS Server

**This step is mandatory.** Never assume, guess or reuse a code
location. Ask the user, before running any other command, which of the
two following options to use:

1. **An existing local checkout** — the user provides its absolute path
   on the NFS server (the `zuul` account on the controller is the usual
   place, e.g. `/home/zuul/neutron`).
2. **A git repository to download** — the user provides the repository
   URL (for example `https://opendev.org/openstack/neutron`), plus
   optionally the branch, tag or Gerrit ref to check out and the
   directory to clone into. When the directory is not given, clone into
   the home directory of the account used on the NFS server — ask which
   one it is, typically `/home/zuul` or `/home/ospng`.

Do not proceed to [Step 2](#step-2-create-local-nfs-storage) until the
user has answered; the answer to this question defines `CODE_PATH`.

### Option A: Existing checkout

Just validate that the path exists and is readable on the NFS server:

```bash
ls -ld "${CODE_PATH}"
```

### Option B: Clone the repository

On the **NFS server**, derive the directory name from the repository
URL, clone it and check out the requested ref:

```bash
export CODE_DIR="${CODE_DIR:-$HOME}"   # e.g. /home/zuul or /home/ospng
export REPO_NAME="${REPO_NAME:-$(basename "${REPO_URL}" .git)}"

git clone "${REPO_URL}" "${CODE_DIR}/${REPO_NAME}"

# Only when a branch, tag or Gerrit ref was requested; otherwise the
# clone already sits on the repository's default branch.
if [ -n "${REPO_REF}" ]; then
    git -C "${CODE_DIR}/${REPO_NAME}" fetch origin "${REPO_REF}"
    git -C "${CODE_DIR}/${REPO_NAME}" checkout "${REPO_REF}"
fi

CODE_PATH="${CODE_DIR}/${REPO_NAME}/${REPO_SUBDIR}"
```

`REPO_SUBDIR` is the part of the repository that is mounted into the
pod: for neutron it is `neutron` (so that `CODE_PATH` ends up being
`<repo>/neutron`, matching `MOUNT_PATH` below), while projects that
ship a flat, single-package tree use an empty value.

Before exporting the share, confirm `CODE_PATH` is what the pod really
needs, for example that the service's package directory is there:

```bash
ls -ld "${CODE_PATH}"
```

## Step 2: Create Local NFS Storage

On the **NFS server** (typically the controller), export the code directory:

```bash
echo "${CODE_PATH} ${NFS_SUBNET}(rw,sync,no_root_squash)" >> /etc/exports
exportfs -r
```

## Step 3: Enable NFS and Firewall Services

```bash
systemctl start nfs-server
systemctl enable nfs-server
systemctl start firewalld
systemctl enable firewalld
```

If `firewalld` is running and blocks NFS traffic, add an nftables rule
to allow it:

```bash
nft add rule inet firewalld filter_IN_libvirt_pre accept
```

Verify the export is visible:

```bash
showmount -e ${NFS_SERVER}
```

## Step 4: Create PV and PVC

On the **controller** (logged into OCP), create the PersistentVolume and
PersistentVolumeClaim:

```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolume
metadata:
  name: ${SERVICE}-code
spec:
  capacity:
    storage: 1Gi
  volumeMode: Filesystem
  accessModes:
    - ReadOnlyMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ${SERVICE}-code
  mountOptions:
    - nfsvers=4.1
  nfs:
    path: ${CODE_PATH}
    server: ${NFS_SERVER}
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ${SERVICE}-code-dev
  namespace: openstack
spec:
  storageClassName: ${SERVICE}-code
  accessModes:
    - ReadOnlyMany
  resources:
    requests:
      storage: 1Gi
EOF
```

Verify PV and PVC are bound:

```bash
oc get pv ${SERVICE}-code
oc get pvc ${SERVICE}-code-dev -n openstack
```

## Step 5: Add ExtraMount to the OSCP CR

Patch the OpenStackControlPlane to mount the code into the service pod:

```bash
oc patch openstackcontrolplane ${OSCP_NAME} -n openstack --type merge -p '
spec:
  '${SERVICE}':
    template:
      extraMounts:
        - name: '${SERVICE}'-code
          extraVol:
            - extraVolType: '${SERVICE}'-code
              mounts:
                - mountPath: '${MOUNT_PATH}'
                  name: '${SERVICE}'-code
              volumes:
                - name: '${SERVICE}'-code
                  persistentVolumeClaim:
                    claimName: '${SERVICE}'-code-dev
                    readOnly: true
'
```

## Step 6: Verify the Pod

Wait for the pod to be recreated and check the mount:

```bash
oc get pods -n openstack -l service=${SERVICE} -w
```

Once the pod is running, confirm the volume is mounted:

```bash
oc describe $(oc get pods -n openstack -l service=${SERVICE} -o name | head -1) -n openstack | grep -A5 "Mounts:"
```

Check that the code files are visible inside the pod:

```bash
oc exec $(oc get pods -n openstack -l service=${SERVICE} -o name | head -1) -n openstack -- ls ${MOUNT_PATH}
```

## Workflow Summary

```
Task Progress:
- [ ] Ask the user: existing code path, or git repository URL to clone
      (default clone dir: the account's home, e.g. /home/zuul or
      /home/ospng)
- [ ] Access RHOSO controller and oc login (rhoso-access subskill)
- [ ] Collect variables (SERVICE, CODE_PATH, NFS_SERVER, etc.)
- [ ] Validate the checkout or clone the repository at the requested ref
- [ ] Export NFS share and reload exports
- [ ] Start nfs-server and firewalld; add nft rule if needed
- [ ] Create PV and PVC; verify they are bound
- [ ] Patch OSCP CR with extraMount
- [ ] Verify pod recreated with the code volume mounted
```

## Cleanup

To remove the code mount and restore the original pod:

1. Remove the `extraMounts` entry from the OSCP CR (use `oc edit` or
   patch with the original spec).
2. Delete the PVC and PV:

```bash
oc delete pvc ${SERVICE}-code-dev -n openstack
oc delete pv ${SERVICE}-code
```

3. Remove the NFS export from `/etc/exports` and reload:

```bash
exportfs -r
```

## Troubleshooting

- **PVC stuck in Pending**: Check that the PV `storageClassName` matches
  the PVC and that the NFS server is reachable from all OCP nodes.
- **Pod fails to start**: Check events with
  `oc describe pod <pod> -n openstack` — look for mount errors.
- **Permission denied inside pod**: Verify the NFS export has
  `no_root_squash` and the subnet is correct.
- **Code changes not visible**: NFS caches aggressively; try
  `mount -o remount` inside the pod or restart the pod with
  `oc delete pod <pod> -n openstack`.
- **`CODE_PATH` missing after clone**: `REPO_SUBDIR` was set wrong — check
  the repository layout (`ls "${CODE_DIR}/${REPO_NAME}"`) and point
  `CODE_PATH` at the directory that must replace the installed package.
