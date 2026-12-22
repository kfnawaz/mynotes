# Meeting Summary – Atlan Orchestrator & Application Upgrade Lifecycle

**Date:** December 22, 2026  
**Objective:** Understand the application redeployment mechanism, orchestrator self-upgrade process, version management, and operational resilience within the JPMC environment.

## 1. Executive Summary

The discussion identified a gap in Atlan's automated upgrade mechanism. Atlan determines the target upgrade version based on the latest release available in its own registry, without considering intermediate versions already procured and available in JPMC's mirrored JFrog registry.

This creates a scenario where an approved and procured version may never be automatically deployed because Atlan has subsequently released a newer version.

Atlan acknowledged this limitation and agreed to discuss potential code changes internally. As an immediate workaround, Atlan will pin the JPMC tenant to version **1.2.1** and verify the automated upgrade through its hourly reconciliation process.

## 2. Application Redeployment Mechanism

The redeploy button in the Atlan UI:

- Redeploys applications managed underneath the Application Orchestrator, not the orchestrator itself.
- Targets the latest application version published by Atlan.
- Attempts to pull the corresponding container image from JPMC's mirrored registry.
- Fails if the requested image has not been procured and mirrored.
- Does not currently provide explicit control over the target application version.

**Expected behavior:** A failed image pull should not terminate the existing running container. Atlan needs to formally confirm this behavior.

## 3. Orchestrator Self-Upgrade Mechanism

Atlan operates an hourly reconciliation loop from its own infrastructure rather than within the JPMC VSI.

```mermaid
flowchart TD
    subgraph ATLAN[Atlan Infrastructure]
        A[Latest published version: 1.2.2] --> B[Hourly reconciliation loop]
    end
    subgraph JPMC[JPMC Infrastructure]
        C[Running orchestrator: 1.1.9] --> D[Attempt to pull 1.2.2 from JFrog]
        D --> E{Target image available?}
        E -->|No| F[Upgrade fails]
        G[Procured version 1.2.1] -.-> H[Available version skipped]
        F --> H
    end
    B -->|Upgrade request: 1.2.2| C
```

### Current Version Status

| Version source | Version | Status |
|---|---|---|
| JPMC running orchestrator | 1.1.9 | Running |
| JPMC mirrored JFrog registry | 1.2.1 | Procured |
| Atlan latest published release | 1.2.2 | Not procured |

Atlan currently compares only the running version and the latest vendor release. It does not discover or evaluate the versions available within JPMC's mirrored registry. Consequently, version 1.2.1 is skipped, and the automated upgrade attempts to deploy unavailable version 1.2.2.

## 4. Proposed Enhancement – Registry-Aware Version Management

JPMC recommended that Atlan enhance its upgrade mechanism to consider three independent version states.

```mermaid
flowchart TD
    A[Running version: 1.1.9] --> D[Version reconciliation engine]
    B[JPMC registry: 1.2.1] --> D
    C[Atlan registry: 1.2.2] --> D
    D --> E[Evaluate availability, approval and compatibility]
    E --> F[Select highest eligible version: 1.2.1]
    F --> G[Safely upgrade orchestrator]
```

The enhanced mechanism should:

- Identify the currently deployed version.
- Discover versions available within the customer registry.
- Compare them against Atlan's published releases.
- Select the highest available, approved and compatible version.
- Allow customers to pin or explicitly select a version.
- Preserve the running container if an upgrade fails.
- Provide clear upgrade status, failure reasons and retry visibility.

Atlan acknowledged the recommendation and confirmed that implementing this capability would require code changes and internal discussions.

## 5. Immediate Workaround

Atlan agreed to pin the JPMC tenant to version **1.2.1**.

1. Atlan pins the tenant to version 1.2.1.
2. The hourly reconciliation loop detects the target version.
3. An upgrade workflow is submitted to the JPMC worker.
4. The worker pulls version 1.2.1 from JFrog.
5. The orchestrator automatically upgrades from 1.1.9 to 1.2.1.
6. JPMC verifies the deployed version and performs regression testing.

No manual deployment through the JPMC pipeline should be necessary if the automated workflow operates as expected.

If the automated upgrade fails, Atlan will investigate the root cause and provide manual upgrade instructions involving the Docker Compose configuration, environment version references and deployment pipeline.

## 6. Operational Resilience and Release Management

Atlan clarified that customers are expected to adopt new releases at their own pace. New releases may continue to trigger upgrade attempts even when the corresponding images have not been mirrored into the customer registry. These failed attempts are expected to be non-disruptive.

Atlan will explicitly communicate critical security vulnerabilities or releases requiring customer attention.

### Open Questions

| Open question | Status |
|---|---|
| Does a failed image pull preserve the existing running container? | Pending confirmation |
| Can an approved intermediate version be automatically deployed? | Enhancement required |
| Can customers independently pin target versions? | Enhancement discussion |
| Can repeated failed upgrade attempts be avoided? | Unresolved |
| Does the hourly self-upgrade work without manual intervention? | Pending validation |

## 7. Performance Benchmarking

No significant workflow execution issues were reported during the meeting. However, JPMC intends to establish a performance baseline to detect future degradation.

Recommended benchmark metrics:

| Metric | Purpose |
|---|---|
| Median execution time (P50) | Normal workflow performance |
| P95 execution time | Slow-running workflows |
| Workflow success rate | Execution reliability |
| Queue wait time | Scheduling efficiency |
| Asset processing throughput | Connector performance |
| Resource utilization | Infrastructure capacity |
| Upgrade duration | Deployment efficiency |
| Failed upgrade attempts | Operational stability |

These metrics should be captured during regression testing and used as a reference for future releases.

## 8. Action Items

| # | Action | Owner | Target |
|---|---|---|---|
| 1 | Pin JPMC tenant to orchestrator version 1.2.1 | Atlan | Immediate |
| 2 | Verify automated orchestrator upgrade | Atlan / JPMC | Within approximately one hour of pinning |
| 3 | Confirm existing container remains operational during failed image pulls | Atlan | Email follow-up |
| 4 | Provide RCA and manual upgrade steps if self-upgrade fails | Atlan | Upon failure |
| 5 | Discuss three-way version reconciliation enhancement internally | Atlan Engineering | TBD |
| 6 | Update and circulate technical questions based on the discussion | JPMC | Immediate |
| 7 | Include additional Atlan engineering contacts in the email thread | JPMC | Immediate |
| 8 | Conduct regression testing | JPMC | Year-end |
| 9 | Establish workflow performance benchmarks | JPMC | During regression testing |
| 10 | Provide engineering support during year-end testing | Atlan | Ongoing |

## 9. Key Architectural Recommendation

The fundamental issue is that **vendor release availability should not be treated as customer deployment readiness.**

For a regulated enterprise environment such as JPMC, the lifecycle should distinguish between:

```mermaid
flowchart TD
    A[Vendor release: Atlan publishes new version] --> B[Enterprise procurement: security review, approval and image mirroring]
    B --> C[Customer-approved target version: explicit deployment eligibility]
    C --> D[Automated deployment: preflight checks and safe upgrade]
    D --> E[Operational verification: health checks, regression testing and rollback capability]
```

The customer-approved version should be the authoritative deployment target, rather than the latest version available in Atlan's registry.

This should be registered as a **formal product enhancement requirement**, not merely treated as a one-time deployment issue.

## 10. Meeting Outcome

The immediate upgrade path has been agreed upon, but successful execution has not yet been confirmed. The long-term version management enhancement and container resilience guarantees remain open.

**Note:** The future-state architecture and detailed benchmarking metrics are recommendations derived from the discussion, not commitments already made by Atlan.
