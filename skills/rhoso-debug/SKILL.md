---
name: rhoso-debug
description: >-
  Access, debug, and test code on a RHOSO 18.0 testing environment deployed
  on baremetal. Use when the user asks to connect to a RHOSO environment,
  debug OpenStack on OpenShift, inspect OCP cluster nodes, check OpenStack
  operators or services, patch the OpenStackControlPlane, test code in
  RHOSO, mount code into an OpenStack pod, create an NFS share for a
  service, retrieve or change a pod container image, collect or analyze a
  must-gather, debug the control plane or the EDPM data plane nodes, or
  mentions RHOSO, RHOSO 18, baremetal cluster, or OCP OpenStack.
---

# RHOSO 18.0 Environment Operations

Single entry point for operating a Red Hat OpenStack Services on OpenShift
(RHOSO) 18.0 testing environment deployed on a baremetal node.

Determine what the user needs, then read **only** the matching subskill:

- **Access, inspect, or debug the environment** (SSH to the cluster,
  `oc login`, inspect pods/operators/OSCP status, patch the OSCP CR) →
  Read [rhoso-access/SKILL.md](rhoso-access/SKILL.md)
- **Test local code changes live in a service pod** (NFS share, PV/PVC,
  extraMounts) → ask the user first for the code location: either an
  existing absolute path on the NFS server or a git repository URL to
  clone (default clone directory: the account's home, e.g. `/home/zuul`
  or `/home/ospng`); then
  Read [rhoso-code/SKILL.md](rhoso-code/SKILL.md)
- **Retrieve the image a pod is running or change a service container
  image** (pod images, `containerImage`, image rollout) →
  Read [rhoso-openstack-image/SKILL.md](rhoso-openstack-image/SKILL.md)
- **Debug the control plane** (OSCP not Ready, service CR conditions,
  operator health, crashing pods, MariaDB/RabbitMQ/Keystone/OVN debugging) →
  Read [rhoso-ctlplane-debug/SKILL.md](rhoso-ctlplane-debug/SKILL.md)
- **Debug the data plane / EDPM nodes** (dataplane deployments, AnsibleEE
  jobs, node SSH access, on-node containers, ansible tags/limits re-runs) →
  Read [rhoso-edpm-debug/SKILL.md](rhoso-edpm-debug/SKILL.md)
- **Collect or analyze a must-gather** (full environment snapshot, SOS
  reports, database dumps, omc analysis) →
  Read [rhoso-must-gather/SKILL.md](rhoso-must-gather/SKILL.md)

Subskills may be run in sequence: code testing requires environment
access first (rhoso-access), and rhoso-code says so in its prerequisites.
