# Platform Terraform Modules

![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.6-purple?logo=terraform)
![License](https://img.shields.io/badge/License-MIT-green)
![Platform](https://img.shields.io/badge/Platform-Engineering-blue)

Terraform modules designed for Platform Engineering self-service. Abstracts infrastructure complexity behind simple, developer-friendly interfaces with secure defaults, policy enforcement, and automatic cost tracking.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Modules](#modules)
- [Quick Start](#quick-start)
- [Policy Enforcement](#policy-enforcement)
- [Backstage Integration](#backstage-integration)
- [Cost Tracking](#cost-tracking)
- [Contributing](#contributing)
- [License](#license)

## Overview

- **Simplified interfaces** abstracting complex provisioning
- **Secure defaults** following production best practices
- **Policy enforcement** via code (naming, tagging, security)
- **Automatic cost tags** for FinOps and chargeback
- **Backstage catalog integration** for service discovery
- **Comprehensive outputs** for downstream consumption

## Prerequisites

- Terraform >= 1.6
- Kubernetes cluster
- Cloud provider credentials (AWS/GCP)
- Vault (for secrets module)

## Project Structure

```
platform-terraform-modules/
├── modules/
│   ├── namespace-factory/
│   ├── team-onboarding/
│   ├── environment-provisioner/
│   ├── database-provisioner/
│   ├── secrets-provisioner/
│   ├── dns-record/
│   ├── certificate/
│   └── monitoring-stack/
├── examples/
│   ├── complete-team-setup/
│   └── database-with-monitoring/
└── README.md
```

## Modules

| Module | Description | Creates |
|--------|-------------|---------|
| **namespace-factory** | K8s namespace with all resources | Namespace, Quotas, LimitRanges, NetworkPolicies, RBAC |
| **team-onboarding** | Complete team provisioning | Namespaces (dev/staging/prod), RBAC, Vault, DNS |
| **environment-provisioner** | Full environment setup | VPC, EKS/GKE, Databases, Storage, Monitoring |
| **database-provisioner** | Self-service database | RDS/CloudSQL, Credentials in Vault, Monitoring |
| **secrets-provisioner** | Vault integration | Vault paths, Policies, K8s auth, External Secrets |
| **dns-record** | Automated DNS management | Route53/Cloud DNS records, SSL certificates |
| **certificate** | TLS via cert-manager | Certificate CRD, Issuer configuration |
| **monitoring-stack** | Per-namespace observability | Prometheus rules, Grafana dashboards, AlertManager |

## Quick Start

### Namespace Factory

```hcl
module "team_namespace" {
  source = "./modules/namespace-factory"

  team_name   = "alpha"
  environment = "production"

  resource_quota = {
    cpu_requests    = "8"
    cpu_limits      = "16"
    memory_requests = "16Gi"
    memory_limits   = "32Gi"
    pods            = 50
  }

  rbac_groups = {
    admin  = ["team-alpha-leads"]
    editor = ["team-alpha-devs"]
    viewer = ["team-alpha-qa"]
  }
}
```

### Team Onboarding

```hcl
module "team_alpha" {
  source = "./modules/team-onboarding"

  team_name    = "alpha"
  team_email   = "alpha@company.com"
  cost_center  = "engineering-alpha"
  environments = ["dev", "staging", "prod"]
  vault_paths  = ["secret/team-alpha"]
  dns_zone     = "alpha.company.internal"
}
```

## Policy Enforcement

All modules enforce:

- **Naming conventions** via the naming-convention module
- **Mandatory tags/labels**: team, environment, cost-center, managed-by
- **Resource limits** with maximum caps per environment
- **Network policies** default deny with explicit allow
- **Encryption** enabled by default for all data services

## Backstage Integration

Modules generate Backstage catalog entities as outputs for automatic service discovery.

## Cost Tracking

| Tag | Source | Description |
|-----|--------|-------------|
| `team` | Input | Owning team |
| `cost-center` | Input | Billing allocation |
| `environment` | Input | Environment tier |
| `managed-by` | Static | `terraform` |
| `module` | Static | Module name |

## Contributing

1. Fork the repository
2. Add modules with simplified interfaces
3. Include examples and documentation
4. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
