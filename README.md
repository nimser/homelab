# Homelab

GitOps-managed homelab infrastructure using Kubernetes (Talos), FluxCD, and SOPS.

## Design Choices

**Talos Linux** for location-independent provisioning — the same config deploys identically on a home Thinkpad or a cloud VM when home network access is lost. The immutable, declarative OS eliminates manual node management and reduces the attack surface.

**Single-node clusters** with no in-place upgrades — nodes are disposable. When updates or changes are needed, the entire node is reprovisioned from scratch rather than patched in place. This eliminates upgrade drift and ensures every node is always in a known-good state.

## Getting Started

When setting up a new dev environment or reprovisioning nodes, you'll need the right secrets and tools.


### Node Provisioning

Both `rammus` and `karma` nodes are managed using Talos Linux. To provision a node:

1. Boot the physical host using the Talos Linux ISO.
2. Run the unified provisioning script from the repository root:
   ```bash
   ./scripts/provision-node.sh <cluster-name> <node-ip>
   ```
   *Note: This script automatically handles Tailscale machine cleanup, Talos machine config generation, Kubernetes bootstrapping, and FluxCD installation.*

For detailed information on Talos administration, recovering cluster access, patching, or network configuration, see [Talos administration docs](docs/talos.md).

---

## Architecture

This homelab uses a **dual-cluster** setup with distinct purposes:

### Rammus (`rammus`) - Application Cluster

Main application cluster running user-facing services.

- **Path**: `clusters/rammus`
- **Apps**: `apps/rammus`
- **Infrastructure**: `infrastructure/controllers/rammus`, `infrastructure/configs/rammus`
- **Monitoring**: `monitoring/controllers/rammus`, `monitoring/configs/rammus`

### Karma (`karma`) - Storage/Backup Cluster

Single-node cluster dedicated to running RustFS as a backup storage target.

- **Path**: `clusters/karma`
- **Apps**: `apps/karma`
- **Infrastructure**: `infrastructure/configs/karma`

## Applications

### Soft Serve (`ss.tn.example.com`)

Private, self-hosted Git server for securely hosting Gopass password stores.
Accessible via Tailscale zero-trust network.

- **Endpoint**: `ssh://ss.tn.example.com:22`
- **Authentication**: FIDO2 SSH keys (`sk-ssh-ed25519`)
- **Storage**: local-path PVC (10Gi)
- **Namespace**: `soft-serve`
- **Network**: Tailscale (no port forwarding required)
- **Cluster**: rammus

#### Prerequisites

- Tailscale client installed and connected to the tailnet
- Appropriate ACL tags configured for access

#### Gopass Remote

```bash
gopass remotes add ssh://ss.tn.example.com/gopass.git
```

### Audiobookshelf

Self-hosted audiobook and podcast server.

- **Cluster**: rammus

### Linkding

Self-hosted bookmark manager.

- **Cluster**: rammus

### RustFS

Rust-based file storage service for backup targets.

- **Cluster**: karma
- **Namespace**: rustfs
- **Storage**: local-path PVC (100Gi)

## Monitoring

[Grafana](https://gfn.tn.example.com) provides a GitOps-managed **Homelab Overview**
for rammus CPU, RAM, disk, pod health and restarts. Access requires Tailscale.
See the [monitoring guide](docs/monitoring.md) for usage and configuration.
See [notifications](docs/notifications.md) for what triggers an alert and when.

## Infrastructure

- **GitOps**: FluxCD
- **Secrets**: SOPS + Age encryption
- **Storage**: local-path provisioner
- **Networking**: Tailscale zero-trust network for service exposure

## Backups

Two data classes, backed up independently:

- **Postgres** (CloudNativePG + barman-cloud): continuous WAL archiving plus
  daily base backups to RustFS on karma (14d) and to offsite S3 (30d). Both
  tiers support point-in-time recovery.
- **S3 objects** (Teable attachments): nightly `rclone sync` from RustFS to a
  versioned offsite S3 bucket, 30d of noncurrent versions.

See [recovery strategy](docs/recovery.md) for per-app coverage, restore
procedures, and known gaps.

## Contributing

This repository is a mirror of a private one. It publishes the paths its allowlist names, so it may be a
subset of the project, and its history is regenerated from the source: tags are absent and commits can be
replaced. Pull requests cannot land here.
