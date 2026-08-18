# PhiWeave AI Architecture

## Goal

The long-term AI experience should resemble a system computer rather than a
chatbot bolted onto a desktop.

A user should be able to express intent such as:

> Investigate why node 4 is slower than the rest of the system, compare its
> recent behavior with the cluster, and prepare a safe migration if a process is
> responsible.

The AI layer should inspect the real system, plan an action, apply policy,
execute through constrained APIs, verify the result, and explain what happened.

```text
natural language
      |
      v
understanding
      |
      v
system state
      |
      v
planning
      |
      v
policy / authorization
      |
      v
execution
      |
      v
verification
      |
      v
explanation
```

## Kernel boundary

The language model must not run in the kernel and should not receive an
unrestricted root shell as its primary control interface.

```text
AI coordinator
      |
      v
PhiWeave Action API
      |
      v
capability / policy engine
      |
      v
kernel + system services
```

Possible actions include:

- inspect cluster state
- inspect a process
- migrate a process
- checkpoint/restart a process
- change placement policy
- isolate or prepare removal of a node
- query communication/memory pressure
- change scheduler policy within authorized limits

High-risk operations should support explicit human approval.

## Capability model

The action layer should expose explicit permissions such as:

```text
READ_CLUSTER_STATE
MIGRATE_OWN_PROCESS
MIGRATE_ANY_PROCESS
CHECKPOINT_PROCESS
CHANGE_SCHED_POLICY
HOTPLUG_NODE
ISOLATE_NODE
SHUTDOWN_NODE
```

The existing Kerrighed capability work is therefore relevant to the future AI
security model.

## Three AI layers

### PhiWeave Assistant

Conversation, explanation, documentation, diagnostics and user interaction.

### PhiWeave Agent

Planning and authorized multi-step operations against the Action API.

### PhiWeave Autonomic Layer

Policy-bounded continuous optimization and recovery, for example placement,
resource balancing, fault response and migration.

The autonomic layer should be introduced only after observability and
deterministic control interfaces are mature.

## AI-aware scheduling

The AI should not make decisions in the kernel's hot scheduling path. Instead,
it can produce high-level policy which the deterministic scheduler enforces.

Examples:

```text
interactive workload
  -> prefer low-latency nodes
  -> keep near user session
  -> avoid overloaded accelerators

large numerical batch
  -> maximize throughput
  -> prefer manycore compute
  -> migration allowed
```

## Heterogeneous resource understanding

The system should expose resources by capability rather than by hard-coded
physical identity:

```text
CPU node
KNC manycore node
GPU
storage backend
low-latency node
high-memory node
```

The AI can then reason about placement without applications having to know the
topology.

## Observability requirements

The AI architecture depends on structured system telemetry rather than log-text
guessing. Useful inputs include:

- KRGRPC latency, throughput, queue depth and low-memory state
- KDDM object ownership, flushes and relocation latency
- KerMM migratable pages, reclaim, injection and migration
- scheduler load and placement
- hotplug/barrier/coordinator latency
- node topology and health
- device-proxy queue and RMA behavior

This aligns with the post-port optimization instrumentation roadmap.

## Verification rule

An AI action is not successful because a command returned successfully. The
system must expose postconditions that let the agent verify the requested state.

Examples:

- after migration: verify new process location and continued execution
- after node isolation: verify no new placement and no required distributed
  ownership remains
- after policy change: verify policy generation/version and affected workload
- after device reconfiguration: verify frontend/backend state agrees

## Distributed AI services

AI services themselves may eventually run as PhiWeave workloads. Supporting
services could migrate or restart on other nodes, while a logical coordinator
maintains system-level context.

This is a future direction, not a requirement for the first implementation.

## Design principle

AI is not an application glued to PhiWeave.

PhiWeave should be designed to be observable, explainable and safely controllable
by an AI system without giving the model unrestricted authority over the
machine.
