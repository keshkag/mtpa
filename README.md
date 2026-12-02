# MTPA

**Declarative deployment, centralized infrastructure governance, and lifecycle management for Linux-hosted applications.**

MTPA is a multi-tenant application orchestration and infrastructure management platform built on mature technologies including Parse Server, Ansible, Node.js, Angular, MongoDB, and Apache HTTP Server.

It brings application deployment, infrastructure configuration, network security, operational automation, and service lifecycle management into a single centrally governed environment. From one Control Host, operators can manage multiple applications, services, databases, gateways, and Linux hosts without turning every application into a separate infrastructure project.

MTPA is designed for native Linux deployments, including on-premises environments, private clouds, virtual machines, and dedicated servers. It supports both compact single-host installations and distributed multi-host landscapes without requiring Kubernetes or a container orchestration layer.

> **Project status:** The architecture described here follows MTPA Solution Architecture Blueprint Enterprise Edition 2.20 and Tenant Bundle Contract EE 1.3.0. Availability and production readiness of individual capabilities depend on the exact release and its qualification evidence. The 1.3.93 engineering distribution is **not for production**.

## Contents

- [Why MTPA?](#why-mtpa)
- [Key capabilities](#key-capabilities)
- [Architecture](#architecture)
- [Tenant application model](#tenant-application-model)
- [Infrastructure and deployment topologies](#infrastructure-and-deployment-topologies)
- [Security](#security)
- [Operations and recovery](#operations-and-recovery)
- [Technology stack](#technology-stack)
- [Getting started](#getting-started)
- [Repository structure](#repository-structure)
- [API and automation](#api-and-automation)
- [Documentation and quality](#documentation-and-quality)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)
- [Licensing](#licensing)

## Why MTPA?

Deploying an application is rarely just a matter of starting a process. Real application landscapes require host provisioning, runtime dependencies, databases, service identities, network policies, certificates, credentials, operational procedures, and reliable evidence that a deployment actually works.

MTPA addresses these concerns through one consistent operating model:

- **One Control Plane:** a central authority for infrastructure inventory, policies, resource ownership, and application lifecycle.
- **Declarative applications:** applications describe the services, routes, dependencies, and capabilities they need rather than supplying arbitrary privileged installation scripts.
- **Native execution:** workloads run as ordinary Linux services under `systemd`, with direct process ownership and native restart and reboot behavior.
- **Repeatable operations:** installation, updates, and configuration changes reconcile current infrastructure with authorized desired state.
- **Precise isolation:** independent tenants can share physical infrastructure without sharing application credentials or lifecycle ownership.
- **Evidence-driven automation:** deployment success is based on verified runtime state, not merely a successful shell command or playbook exit code.

MTPA builds on Ansible rather than replacing it. Ansible provides the execution and configuration-management foundation; MTPA adds persistent inventory, application contracts, centralized resource planning, authorization, operator workflows, and lifecycle evidence.

## Key capabilities

The following capabilities describe the platform's architecture and product scope. Consult the release documentation for implementation and qualification status.

| Capability | Description |
| --- | --- |
| Host management | Enroll Linux hosts, discover network identities, assign roles, organize host groups, govern component versions, and reconcile configuration. |
| Tenant lifecycle | Upload, validate, create, install, update, reapply, pause, resume, restart, and delete application tenants under explicit ownership and retention rules. |
| Application runtime | Deploy Parse-based applications, static frontends, native API services, workers, scheduled tasks, one-shot services, and governed Java execution units. |
| Multi-host placement | Separate gateways, application runtimes, databases, and managed services across registered hosts; support declared service replicas. |
| Global Resource Authority | Allocate and track typed resources, ports, listeners, routes, namespaces, and dependencies through a single persistent authority and scoped compare-and-swap (CAS). |
| Network v2 | Compile complete host-network and firewall configurations from global topology, tenant declarations, and registered operator policies. |
| Web publication | Govern Apache virtual hosts, static and SPA applications, reverse proxies, HTTP(S), WebSocket upgrades, CORS, route precedence, and explicit deny policies. |
| TLS and certificates | Govern site transport, certificate issuance/import, renewal, validation, and certificate inventory. |
| Database management | Provision and govern managed MongoDB services and tenant namespaces, register external MongoDB assets, and validate authenticated access and required transaction capabilities. |
| Secret management | Govern tenant-scoped protected bindings, runtime credential projection, explicit rotation, and sanitized evidence. |
| Runtime upgrades | Plan and execute scoped component changes while protecting unrelated tenants and infrastructure. |
| Service Operations | Run authorized operational procedures with defined prerequisites, approvals, execution adapters, and evidence. |
| Backup and recovery | Govern backup policies, recovery artifacts, restore, sandbox cloning, MongoDB relocation, and disaster-recovery workflows. |
| Release rollout | Promote an approved tenant artifact from a reference environment to selected target tenants through their ordinary governed Update operations. |
| Execution management | Track foreground and background Jobs, current execution ownership, conflicts, progress, findings, and terminal results. |
| Monitoring and reporting | Inspect host and service observations, operational findings, alerts, Job history, logs, artifacts, and reports. |
| Operator console | Use an Angular web interface for platform administration, tenant operations, network visibility, security, and diagnostics. |
| Automation interfaces | Integrate with versioned Control and Agent APIs, CLI workflows, and authorized automation clients. |
| Platform maintenance | Install and update Control independently from application tenant lifecycles; govern maintenance and authorized resource cleanup. |

## Architecture

MTPA separates **policy and planning**, **execution**, **runtime ownership**, and **verification**. The Control Host is the single logical authority; managed hosts are execution targets, not independent resource planners.

```mermaid
flowchart TD
    OP[Operators and automation clients]
    AG[Registered host agents]
    GW[Control gateway / Apache HTTP Server]
    UI[Angular operator console]
    CP[Control Parse / Cloud Code]
    RA[Global Resource Authority and Job admission]
    DB[(Control MongoDB)]
    RUN[Python Runner / internal API]
    AN[Ansible / SSH]
    OP --> GW
    AG -->|Authenticated Agent API| GW
    GW --> UI
    GW --> CP
    UI --> CP
    CP --> RA
    CP --> DB
    RA --> DB
    RA -->|Authorized scoped Job| RUN
    RUN --> AN
    subgraph MH[Managed Linux hosts]
        SYS[systemd / native services]
        WEB[Apache / application sites]
        APP[Parse / APIs / workers / Java]
        NET[Network v2 / nftables]
        MDB[(Managed MongoDB)]
    end
    AN --> SYS
    AN --> WEB
    AN --> NET
    AN --> MDB
    SYS --> APP
    WEB --> APP
    APP --> MDB
    APP --> EXT[(Registered external services)]
    AN -. Verified readback .-> RUN
    RUN -. Job evidence .-> CP
```

### Architectural layers

| Layer | Responsibility |
| --- | --- |
| Operator and integration | Angular UI, public APIs, authorization-aware workflows, and operator decisions. |
| Control and policy | Parse Cloud Code owns desired state, inventory, RBAC, application admission, lifecycle policy, and operational governance. |
| Persistence and resource planning | MongoDB-backed Control state, typed resource ownership, scoped CAS, immutable plans, and durable Job records. |
| Execution | Python Runner coordinates authorized Ansible and SSH execution without becoming a competing policy authority. |
| Native host runtime | Linux, `systemd`, Apache, application processes, MongoDB, and kernel-level network configuration. |
| Verification and evidence | Actual file, process, listener, network, database, TLS, and application observations correlated with the originating Job. |

### How a deployment works

```mermaid
flowchart LR
    A[Validate declaration] --> B[Host and resource preflight]
    B --> C[Materialize desired state]
    C --> D[Activate affected services]
    D --> E[Verify publication and network]
    E --> F[Persist terminal result]
```

An operation is admitted against the current global topology and receives an exact resource scope. The Runner and Ansible materialize the approved plan, activate only affected services, and collect readback. Control records a successful terminal result only when the required observations and scoped commit agree.

Independent operations may run concurrently when their actual resource scopes do not conflict. Shared configuration is reconciled from the current global model rather than from isolated tenant fragments. A failed operation retains its causal finding; a subsequent authorized operation can reconcile corrected desired state after verifying current ownership and execution safety.

### Application runtime independence

MTPA does not remain in the normal application process chain. Installed services use native `systemd` units and are designed to restart and recover on host reboot using valid local runtime material. A temporary Control outage need not interrupt healthy applications on independent hosts. This is not a claim of automatic high availability: actual availability depends on the selected topology, databases, gateways, secret dependencies, and recovery arrangements.

## Tenant application model

A tenant is a governed application deployment with a stable identity, declared resources, runtime bindings, security scope, and independently managed lifecycle. Multiple tenants can represent different applications, environments, customers, or instances of the same solution.

MTPA uses the **Tenant Bundle Contract EE 1.3.0**, a strict, versioned ZIP-based application declaration. Its manifest is located at `mtpa/manifest.json`.

The contract describes:

- **Services:** packaged native processes, workers, scheduled or one-shot tasks, launch profiles, dependencies, resource requirements, and readiness conditions.
- **Targets:** references to admitted platform runtime capabilities or registered dependencies, including optional Parse runtime targets.
- **Routes:** explicit publication and routing from a site/path to static content, a service, a target, or a deny rule.
- **Publication sites:** declared site references and publication requirements, with actual public transport governed by Control.
- **Capabilities:** registered extensions such as protected tenant secret bindings and MongoDB transaction or observability requirements.

Parse and MongoDB are not automatically provisioned simply because a tenant exists. A static site or worker-only tenant can be deployed without an application Parse runtime when its contract does not require one.

The manifest is not a root-level installer. It cannot grant itself access to arbitrary host resources, inject privileged scripts, or override platform-owned security policy. Tenant ZIP admission validates archive integrity, schema, semantic references, ownership, runtime requirements, and resource conflicts.

HTTP/HTTPS and WS/WSS are site-level infrastructure choices. An eligible tenant artifact can be used on an HTTP-only or TLS-enabled site without rewriting its manifest.

For exact manifest syntax, schema constraints, and authoring rules, use the canonical Tenant Bundle Contract EE 1.3.0 specification and its machine-validation package rather than informal examples in this README.

## Infrastructure and deployment topologies

MTPA is designed for role-based placement. The Control Host is installed first; additional managed hosts are enrolled according to their responsibilities.

| Topology | Typical use |
| --- | --- |
| Single host | Compact engineering, development, or demonstration landscapes with colocated platform and application components. |
| Control + application hosts | Separate platform administration from tenant execution and reduce the application dependency on Control maintenance. |
| Split gateway, application, and database hosts | Independently govern public access, application runtimes, and database resources. |
| Multi-application landscape | Manage multiple isolated tenant deployments and shared infrastructure with global resource planning. |
| External database or runtime dependencies | Bind applications to explicitly registered services without silently assuming administrative ownership of those services. |

The platform can manage deployment placement and replication declarations, but does not make a single physical host highly available. Load balancing, data replication, independent failure domains, capacity planning, and disaster recovery must be designed and qualified for each landscape.

## Security

Security is an architectural boundary, not a feature implemented solely in the operator UI.

- Server-side role-based access control (RBAC), scoped automation tokens, expiry, revocation, and audited authorization.
- Signed, bounded Control-to-Runner execution with restricted internal transport.
- Authenticated Agent requests and registered host/source identity validation.
- Exact-source internal service access, centrally governed `nftables` policies, and site-owned TLS configuration.
- Tenant-specific database credentials and namespace ownership, separate from privileged MongoDB administration.
- Protected, versioned secret bindings and instance-private runtime secret projection.
- Native service identities, restrictive filesystem permissions, and `systemd` sandboxing appropriate to the runtime profile.
- Strict archive admission, safe file materialization, and explicit destructive-operation authorization.
- Redacted logs and evidence, with no plaintext credentials or private keys in ordinary operator responses.

MTPA owns the infrastructure security and credential-binding boundary. Applications remain responsible for their business authorization and application-specific cryptography. Unavailable mandatory security capabilities fail closed rather than silently falling back to insecure defaults.

## Operations and recovery

MTPA distinguishes routine lifecycle operations from data recovery and disaster recovery.

- **Install / Update / Reapply:** reconcile a validated declaration with the current authorized infrastructure state.
- **Pause / Resume / Restart:** act on the currently installed runtime according to its declared ownership, without implicitly reinstalling the tenant or replacing its data.
- **Foreground / Background execution:** prioritize interactive operations over unrelated background work while respecting actual resource conflicts and recovery obligations.
- **Backup / Restore / PITR:** govern backup artifacts, policy, retention, recovery-point integrity, and explicitly authorized restores where the release supports the required backend and adapter.
- **Release promotion:** orchestrate the rollout of an approved application artifact through ordinary target-specific tenant updates.
- **Garbage collection:** independently retire only authorized, inactive, unreferenced resources after ownership and reference checks.

A failed deployment is not automatically a successful rollback. MTPA's desired-state reconciliation model distinguishes partial physical changes, last committed identity, actual current observations, and a fresh authorized operation. Remote host changes are not represented as a distributed database transaction.

Service Operations distinguishes executable procedures, evidence-only procedures, and operations that require an unavailable adapter. A diagnostic result must never be presented as a completed infrastructure mutation.

## Technology stack

| Technology | Role in MTPA |
| --- | --- |
| [Ubuntu Server](https://ubuntu.com/server) / Linux | Native operating environment; Ubuntu 24.04 is the documented installer baseline. |
| [Parse Server](https://github.com/parse-community/parse-server) | Control application platform, Cloud Code, data/API services, and optional tenant application runtime. |
| [Node.js](https://nodejs.org/) / JavaScript | Control Cloud execution and runtime tooling. |
| [MongoDB](https://www.mongodb.com/) / WiredTiger | Durable Control data and governed application database services. |
| [Ansible](https://github.com/ansible/ansible) / [Jinja](https://jinja.palletsprojects.com/) | Declarative host configuration, deployment execution, and configuration templating. |
| [Python](https://www.python.org/) / [FastAPI](https://fastapi.tiangolo.com/) / [Uvicorn](https://www.uvicorn.org/) | Runner, internal execution services, validation, and bounded operational helpers. |
| [Angular](https://angular.dev/) / [TypeScript](https://www.typescriptlang.org/) / [RxJS](https://rxjs.dev/) | Operator web console, typed frontend code, and reactive workflows. |
| [Apache HTTP Server](https://httpd.apache.org/) | Public gateway, static publication, reverse proxy, TLS, and application routing. |
| [systemd](https://systemd.io/) | Native service supervision, process identities, scheduling, and reboot lifecycle. |
| [nftables](https://netfilter.org/projects/nftables/) / [OpenSSH](https://www.openssh.com/) | Host network policy and secure management transport. |
| [Certbot](https://certbot.eff.org/) / [Let's Encrypt](https://letsencrypt.org/) | Supported ACME certificate issuance and renewal workflows. |
| S3-compatible object storage | Governed external artifact and backup storage where configured. |

Dependency versions are governed by the selected release and its manifests, lockfiles, runtime profiles, and qualification evidence. The technology list is not a request to install the latest upstream versions independently.

## Getting started

### Prerequisites

- A dedicated Ubuntu Server 24.04 Control Host meeting the selected release's requirements.
- Administrative access to the Control Host and authorized SSH/sudo access to additional managed hosts.
- Sufficient CPU, RAM, storage, and network capacity for Control and the intended application landscape.
- Appropriate network connectivity, DNS, and certificate material for the chosen publication model.
- A verified, qualified MTPA distribution and any required runtime dependencies or approved local dependency artifacts.

> [!WARNING]
> MTPA assumes ownership of platform-managed configuration on dedicated hosts, including managed services and network policy. Do not run installation or uninstallation on an existing shared server without reviewing the exact release's ownership and data-retention contract. The installer `--fresh` option explicitly destroys prior MTPA-owned platform and tenant state. Do not use it as an upgrade or recovery shortcut.

### Install Control

Extract the approved distribution to a working directory and inspect the release identity and installer help before running any installation:

```bash
cat RELEASE
bash scripts/install-control-ubuntu-24.04.sh --help
```

Follow the installation procedure for that qualified release. Establish Control access and verify its health before enrolling additional hosts.

### Enroll infrastructure and deploy a tenant

1. Sign in to the Control operator console.
2. Register the required Linux hosts and validate management connectivity and service-network identities.
3. Assign host roles and reconcile the required components.
4. Configure publication sites, certificates, database targets, and required security bindings.
5. Upload an EE 1.3.0 tenant bundle.
6. Review the intended placement and initiate the authorized tenant installation.
7. Inspect the corresponding Job, verify terminal evidence, and test the published application.

### Update an existing installation

Use the supported Control Web Update workflow or the qualified CLI update procedure for the selected release. Do not perform a fresh installation to update Control. Application tenant updates are separate governed operations.

For uninstallation, inspect the release's documented retention options and installer ownership boundaries first:

```bash
bash scripts/uninstall-mtpa-ubuntu-24.04.sh --help
```

## Repository structure

The following is a high-level map of the supplied 1.3.93 distribution; individual paths may evolve in later releases.

```text
.
├── ansible/                 # Playbooks, roles, inventory, execution modules
├── cloud/                   # Control Parse Cloud Code and policy modules
├── runner/                  # Python Runner and execution services
├── scripts/                 # Install, update, validation and operational helpers
├── systemd/                 # Native service definitions
├── ui-control-angular/      # Angular operator console and frontend toolchain
├── ansible.cfg              # Ansible configuration
├── RELEASE                  # Distribution release identity
└── README.md
```

The platform's source components, build toolchain, and tenant contract are versioned independently of the applications deployed by MTPA. Consult the exact distribution for additional schemas, runtime helpers, and qualification material.

## API and automation

| Interface | Intended consumer |
| --- | --- |
| `/mtpa-api/v1` | Authorized automation clients: discovery, inventory, bundle upload, host/tenant operations, and Job status. |
| `/mtpa-agent/v1` | Enrolled managed-host agents: signed identity/source admission, telemetry, and approved host actions. |
| Control Cloud Functions | Authenticated operator workflows and Control policy operations. |
| Internal Runner API | Trusted Control execution path; not a public administration endpoint. |
| Published tenant endpoints | Application clients, subject to site routing and application-owned authorization. |

Long-running mutations return a correlated Job identity when admitted. Acceptance into the execution pipeline does not imply completion; clients must inspect the matching terminal Job result and relevant verification evidence. Use the release-specific API contract for request schemas, scopes, and error semantics.

## Documentation and quality

The normative architecture and tenant-facing grammar are defined separately:

- **MTPA Solution Architecture Blueprint EE v2.20** — infrastructure ownership, resource planning, deployment, runtime, security, and recovery architecture.
- **MTPA Tenant Bundle Contract EE v1.3.0** — canonical schema, semantic rules, registered capabilities, and conformance requirements.
- **Release-specific documentation and evidence** — actual implementation, supported dependencies, installation/update procedures, known limitations, and qualification results.

MTPA distinguishes three levels of assurance: architecture defined, implementation conformant, and production qualified. Source tests and offline validation do not establish live deployment readiness. Production qualification requires actual supported-host installation, security checks, runtime and network verification, repeated operations, interruption/recovery tests, and multi-host acceptance as applicable.

## Contributing

For developers and maintainers working on MTPA, changes should preserve the platform's core contracts: one authoritative resource planner, scoped execution, strict tenant admission, native service ownership, global network-policy preservation, protected secrets, and evidence-backed terminal results.

When submitting a change for review, include the problem, affected architecture contract, resource and security boundaries, tests, and known limitations. Do not include production credentials, private keys, live customer data, or sensitive runtime evidence in source contributions or issue reports. Follow the repository owner's contribution and disclosure policies where published.

## Acknowledgements

MTPA stands on the work of many independent software projects and their communities. It would not be possible without the developers, maintainers, contributors, reviewers, documentation authors, and security researchers who build and sustain the technologies on which it depends.

Our particular thanks go to:

- **The Parse Community** and the [Parse Server](https://github.com/parse-community/parse-server) contributors, for a flexible application foundation, Cloud Code, APIs, and the ecosystem that continues the work of the original Parse engineering team.
- **The Ansible community and maintainers**, including the contributors to [`ansible-core`](https://github.com/ansible/ansible) and [`community.mongodb`](https://github.com/ansible-collections/community.mongodb), for making reliable, declarative infrastructure automation possible.
- **The Node.js project and the OpenJS Foundation community**, for the JavaScript runtime and the npm ecosystem that support the platform's application and build layers.
- **The Angular team at Google and the wider Angular community**, for a powerful application framework, tooling, and the foundation of MTPA's operator experience.
- **The Apache Software Foundation and the Apache HTTP Server project**, for decades of work on dependable web infrastructure, reverse proxying, and secure service publication.
- **The MongoDB and WiredTiger teams and contributors**, for the database and storage-engine technologies underlying durable platform and application state.
- **The Python Software Foundation, the Python community, and the FastAPI, Starlette, and Uvicorn maintainers**, for the language and service frameworks used in the execution layer.
- **The Linux, Ubuntu, Debian, systemd, Netfilter, and OpenSSH communities**, for the operating-system, process-management, networking, package-management, and secure transport foundations that make native infrastructure orchestration possible.
- **The Certbot and Let's Encrypt teams**, the Electronic Frontier Foundation, and the Internet Security Research Group, for making certificate automation and secure web publication more accessible.

We also gratefully acknowledge the maintainers of the supporting libraries and tools used by the platform. The following groups are based on the direct dependency declarations and supporting dependency profiles in the supplied engineering distribution.

| Area | Projects and libraries |
| --- | --- |
| Angular and frontend tooling | Angular CLI, Angular Compiler, Angular Build, Angular Localize, TypeScript, RxJS, `tslib`, Zone.js |
| Visualization | Chart.js |
| Frontend delivery and HTTP middleware | Express, compression, Helmet |
| Frontend build ecosystem | Vite, Rolldown, esbuild, PostCSS, Parcel Watcher, LMDB, msgpackr-extract, and their contributors |
| Python HTTP and service execution | FastAPI, Starlette, Uvicorn, Requests, python-multipart |
| Database connectivity | PyMongo, dnspython, MongoDB Node.js Driver, Ansible `community.mongodb` collection |
| Object storage integration | Boto3 and Botocore (AWS SDK for Python) |
| Cryptography and native interfaces | cryptography, CFFI, pycparser |
| Schema and semantic validation | jsonschema, jsonschema-specifications, referencing, attrs, rpds-py |
| Configuration and system automation | Jinja, Ansible modules and collections, Bash, GNU/Linux system utilities |

This acknowledgement extends to **all direct and transitive dependencies**, including the many smaller libraries that make the larger projects possible. Their individual names, versions, notices, and license requirements belong in the corresponding release dependency inventory, lockfiles, and third-party notices. The list above is an expression of gratitude, not a substitute for that inventory.

**Thank you to everyone who contributes to shared software infrastructure, whether by writing code, maintaining packages, reporting defects, reviewing security, improving documentation, or helping others use these technologies.**

## Licensing

MTPA's own licensing and distribution terms are determined by the repository owner and the applicable release terms. This README does not grant a license to MTPA.

Third-party components remain subject to their respective licenses and notices. Their inclusion or acknowledgement does not imply endorsement of MTPA by the upstream projects, foundations, or trademark owners. Consult the applicable release's dependency inventory and third-party notices for exact attribution and redistribution obligations.

---

**MTPA** — one governed infrastructure model, from application declaration to verified runtime.
