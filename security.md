---
layout: default
title: "Security"
lang: en
---
# Security

k8sfoundry creates the infrastructure, so it can also create the networks and their rules.

- **Network:** rules by role, checked with port probes from outside and inside. Implemented for Proxmox VE, Incus and OpenStack; GCP is in progress, Azure is pending.
- **Operating system:** our own pre-built image with the components already installed, suited to environments with restricted outbound access.
- **Identity:** the cluster CA and server token are generated on day zero.
