# Architecture

**Operator topology:** a single Pilot control workstation is the interactive interface. There is no separate development node. Project coding, builds and tests execute on independently admitted workers; persistent services and recoverable state remain separately owned. Public examples do not describe live host identities, active admission or a current capacity inventory.

## System model

![Heterogeneous compute fabric architecture](diagrams/current-fabric.svg)

The diagram draws one representative `cloud-*` ordinal; the archetype's other ordinals are documented in [node specifications](nodes.md) but share the same routing gates.

The public reference separates four archetypes (the execution hardware examples are historical):

1. Pilot owns interactive control, coordination, research and remote-terminal navigation; project execution is delegated;
2. `compute-01` executes bounded CPU, memory, and CUDA workloads;
3. the `cloud-*` ordinals supply ARM64 remote capacity, admitted per ordinal
   because their sizes differ;
4. `deploy-01` prioritizes persistent services, data, artifacts, and recovery.

The [node specifications](nodes.md) publish planning-safe hardware facts. Hardware assignments remain replaceable; access identities and live operations stay private.

## Identity layers

```text
Node Slot          stable logical identity       <purpose>-<ordinal>
  -> Archetype      public responsibility         pilot / compute / cloud / deploy
  -> Hardware       public-safe capacity summary  CPU, memory, accelerator, storage
  -> Installation   private disposable state      OS, drivers, tools, configuration
  -> Operations     restricted mapping            access, ownership, services, evidence
```

Public coordination uses the Node Slot, archetype, and sanitized capacity. Installation and operational mappings stay access-controlled.

## Control and data flow

A work request declares required capabilities and acceptance criteria. The control function compares that contract with admitted node roles, selects an eligible Node Slot, and records an immutable result.

Source control coordinates changes. Artifact storage carries build outputs, reports, datasets, and images. No workflow depends on multiple agents editing one shared writable checkout.

## Workload routing

![Capability-aware workload routing with fail-closed gates](diagrams/workload-routing.svg)

| Workload class | Preferred node | Typical gates |
| --- | --- | --- |
| Operator control, review and remote-terminal feedback | Pilot (control only) | installation health, authenticated connectivity, user-session capacity |
| Project source-writing and build/test feedback | Independently admitted isolated worker | repository contract, architecture, isolation, capacity, writer ownership |
| CPU or memory-intensive build and test | `compute-01` | architecture, resource budget, bounded execution |
| CUDA workload | `compute-01` | accelerator compatibility, runtime verification, thermals |
| ARM64 remote work | an admitted `cloud-*` ordinal sized for the job | architecture, memory ceiling, cost, ownership, storage, recovery |
| ARM64 image build or other memory-heavy work | a build-sized `cloud-*` ordinal | memory ceiling is a gate, not a preference |
| Persistent service or database | `deploy-01` | service owner, capacity, backup, restore, rollback |
| Artifact retention | `deploy-01` or another declared storage role | integrity, retention, ownership, restore evidence |

Routing fails closed when no candidate satisfies every required capability and gate. Manual selection is sufficient until measured demand proves a scheduler is necessary.

## Admission lifecycle

![Fail-closed node admission lifecycle](diagrams/node-admission.svg)

Admission is role-aware. A node can be ready for CPU work while an accelerator role remains gated. Live admission evidence belongs to the private implementation plane, not this repository.

## Public/private boundary

| Public concept plane | Private implementation plane |
| --- | --- |
| Node Slots, archetypes, and logical naming | Hostnames, addresses, users, and access paths |
| Sanitized CPU, memory, GPU, storage, and historical aggregate activity summaries | Current installation details and live utilization |
| Capability and admission concepts | Current admission evidence and authoritative state |
| Abstract routing and artifact flow | Scheduler, CLI, automation, and source code |
| Lifecycle and security principles | Configuration, services, runbooks, owners, and recovery locations |

Credentials and API keys belong in a credential store, not in either repository.

## Evaluation

The published capacity is nominal inventory with documentation evidence dated **2026-08-28**, not a fresh hardware verification or pooled performance. The [measurement coverage table](../README.md#measurement-coverage) links the available [sanitized historical workflow activity dataset](https://github.com/Kitkitkittt/ci-capacity-patterns/blob/main/docs/diagrams/activity-snapshot.json) and [historical execution case study](https://github.com/Kitkitkittt/ci-capacity-patterns/blob/main/docs/SOURCES.md#3-what-we-verified-ourselves-and-what-we-did-not). Workflow conclusions do not establish execution placement or utilization, and historical timing samples do not establish improvement. Hardware and comparable end-to-end benchmarks remain unmeasured; live utilization and admission evidence stay in the private implementation plane.

## Scaling

- Add capacity within an archetype by incrementing the ordinal.
- Add an archetype only when it introduces a distinct responsibility or policy boundary.
- Permit multiple eligible nodes for a workload; choose using current private evidence.
- Keep workload granularity above device-level tensor or memory operations unless a homogeneous, measured use case proves otherwise.
