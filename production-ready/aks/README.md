# Edge Integration Cell on Azure Kubernetes Service (AKS) - production-ready

This page helps you quickly find the right production-ready guidance for SAP Edge Integration Cell (EIC) on AKS.

## Find Information by Goal

Use this section to jump directly to what you need.

| Your goal | Go to |
|---|---|
| Deploy a non-production AKS environment from this repository | [Quickstart AKS deployment](../../quickstart/aks/README.md) |
| Find the production AKS deployment walkthrough | [AKS baseline deployment guide](https://github.com/Azure/aks-baseline#azure-kubernetes-service-aks-baseline-cluster) |
| Understand production architecture expectations | [Production Architecture Direction](#production-architecture-direction) |
| Add SAP EIC-specific production services after the AKS baseline | [Azure PaaS production delta](../azure-paas/README.md) |
| Check SAP EIC prerequisites and sizing | [Knowledge Base: Prerequisites](../../knowledge-base/prerequisites.md) |
| Plan operations, monitoring, and troubleshooting | [Knowledge Base: Runbooks](../../knowledge-base/README.md#runbooks--troubleshooting-runbooks) |
| Continue with SAP-side setup after AKS | [SAP documentation and ELM handover](#sap-documentation-and-elm-handover) |

## Recommended Reading Order

For a production rollout, follow these resources in order. Complete the SAP onboarding step after the AKS foundation and required platform services are ready.

1. [Knowledge Base: Architecture Overview](../../knowledge-base/architecture.md)
2. [Knowledge Base: Prerequisites and sizing](../../knowledge-base/prerequisites.md)
3. [AKS baseline deployment guide](https://github.com/Azure/aks-baseline#azure-kubernetes-service-aks-baseline-cluster)
4. [Azure PaaS production delta (PostgreSQL and Azure Managed Redis)](../azure-paas/README.md)
5. [SAP: Set up and manage Edge Integration Cell](https://help.sap.com/docs/integration-suite/sap-integration-suite/setting-up-and-managing-edge-integration-cell) — complete the SAP-side EIC setup once the AKS cluster and services are ready.
6. [Knowledge Base: Operations and Day-2 runbook](../../knowledge-base/runbooks/operations.md)
7. [Knowledge Base: Troubleshooting runbook](../../knowledge-base/runbooks/troubleshooting.md)

The [quickstart AKS sample](../../quickstart/aks/README.md) is an alternative for non-production evaluation, not a prerequisite or deployment step for the production baseline.

## Deployment Scope and Responsibilities

- This directory is a navigation and architecture guide; it is not a complete, deployable production AKS module.
- The production AKS implementation and its deployment instructions live in the linked [AKS baseline repository](https://github.com/Azure/aks-baseline). Keep its IaC and detailed procedures there rather than copying them into this repository.
- The [quickstart AKS sample](../../quickstart/aks/README.md) is the runnable Terraform path in this repository, but it is intended for non-production use. Do not treat it as a production baseline.
- This accelerator does not automate SAP EIC runtime installation. For that handoff, follow SAP's [current setup and management guide](https://help.sap.com/docs/integration-suite/sap-integration-suite/setting-up-and-managing-edge-integration-cell).

## Production Deployment Path

Use this sequence to move from design to a running EIC environment. The detailed AKS implementation steps are maintained by the upstream baseline project; this page identifies how they fit with the EIC-specific guidance here.

1. **Confirm SAP and platform prerequisites.** Review [SAP's AKS preparation guide](https://help.sap.com/docs/integration-suite/sap-integration-suite/prepare-for-deployment-on-azure-kubernetes-service-aks) and this repository's [prerequisites and sizing guidance](../../knowledge-base/prerequisites.md). Confirm the AKS version is currently supported by SAP before selecting it.
2. **Design and deploy the production AKS foundation.** Start with the upstream [AKS baseline deployment guide](https://github.com/Azure/aks-baseline#azure-kubernetes-service-aks-baseline-cluster). Follow its preparation, certificate and identity, network, cluster bootstrap, and validation steps. Its [deployment documentation](https://github.com/Azure/aks-baseline/tree/main/docs/deploy) contains the detailed procedures and implementation files. Coordinate network and workload ownership with your platform teams; the upstream guide is a learning-oriented, multi-step deployment, not a one-click installer.
3. **Add EIC-specific platform services.** Apply the requirements in [Azure PaaS production delta](../azure-paas/README.md) for PostgreSQL and Azure Managed Redis, along with your organization's networking, security, backup, and monitoring controls. Provision these through your platform's IaC repository; this page describes the target state and checks, not a production Terraform module.
4. **Hand off to SAP for EIC onboarding.** Once the cluster and required services are ready, follow SAP's [Edge Integration Cell setup and management guide](https://help.sap.com/docs/integration-suite/sap-integration-suite/setting-up-and-managing-edge-integration-cell) for ELM and Integration Suite configuration. The AKS baseline's sample workload is for baseline validation; it is not the EIC installation.
5. **Validate and operate the environment.** Complete the [EIC operations](../../knowledge-base/runbooks/operations.md) and [troubleshooting](../../knowledge-base/runbooks/troubleshooting.md) checks, and validate recovery and monitoring against your production requirements.

For a non-production evaluation instead, follow the self-contained [quickstart AKS deployment](../../quickstart/aks/README.md). It provisions the quickstart infrastructure and then hands SAP-specific installation to SAP's documentation; it does not replace the production path above.

## Production Architecture Direction

The production-ready path for this repository is aligned with Azure Well-Architected principles and the AKS baseline architecture.

Design expectations for production scenarios:

- Network segmentation and explicit ingress/egress strategy
- Identity-first access model and least-privilege RBAC
- Security controls for cluster, workload, and secrets
- Operational readiness for upgrades, incident response, and recovery
- Clear separation of concerns between Azure platform setup and SAP EIC runtime onboarding

## AKS Baseline References

Use the baseline references below as the primary source for enterprise AKS architecture patterns.

- [AKS Baseline implementation repository](https://github.com/Azure/aks-baseline)
- [AKS Baseline reference architecture (Microsoft Learn)](https://aka.ms/architecture/aks-baseline)

These references are the foundation for production-grade networking, security, and operations.

## Topic Map

Use this map when you need focused guidance for specific workstreams.

| Topic | Primary reference |
|---|---|
| Core architecture and component model | [knowledge-base/architecture.md](../../knowledge-base/architecture.md) |
| Sizing, versions, and environment prechecks | [knowledge-base/prerequisites.md](../../knowledge-base/prerequisites.md) |
| ELM setup considerations | [knowledge-base/elm-configuration.md](../../knowledge-base/elm-configuration.md) |
| Day-2 operations and maintenance | [knowledge-base/runbooks/operations.md](../../knowledge-base/runbooks/operations.md) |
| Incident triage and diagnostics | [knowledge-base/runbooks/troubleshooting.md](../../knowledge-base/runbooks/troubleshooting.md) |
| Known failure pattern example | [knowledge-base/runbooks/commerce-memory-leak.md](../../knowledge-base/runbooks/commerce-memory-leak.md) |

## SAP Documentation and ELM Handover

This accelerator focuses on Azure infrastructure and operational enablement. For SAP-specific runtime installation and lifecycle steps, continue with SAP documentation:

- [Set up and manage SAP Edge Integration Cell](https://help.sap.com/docs/integration-suite/sap-integration-suite/setting-up-and-managing-edge-integration-cell)
- [Prepare deployment on AKS](https://help.sap.com/docs/integration-suite/sap-integration-suite/prepare-for-deployment-on-azure-kubernetes-service-aks)
- [SAP EIC reference architecture](https://architecture.learning.sap.com/docs/ref-arch/263f576c90/2)

## Working Guidance for Contributors

When extending production-ready AKS content in this repository:

- Prefer linking to AKS baseline resources rather than duplicating baseline implementation content.
- Keep this page as a navigation hub and place deep operational content in the knowledge base.
- Update links in this page whenever new production-ready AKS assets are added.
