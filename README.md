# PhiWeave OS

PhiWeave OS is an operating-system project whose goal is to combine physically
distributed CPUs, memories and I/O devices into one transparent Linux computer.

The initial target is Intel Xeon Phi Knights Corner (KNC). Multiple KNC nodes
run a Kerrighed/K1OM system image while a separate x86_64 host acts primarily as
a physical-device and I/O broker.

The key idea is deliberately different from the usual accelerator model:

> Xeon Phi forms the primary compute system, while the x86_64 host mainly
> provides physical hardware and I/O services.

```text
                         PhiWeave OS

                ┌─────────────────────────┐
                │      Applications       │
                │ POSIX / OpenGL / ALSA… │
                └────────────┬────────────┘
                             │
                ┌────────────▼────────────┐
                │   Kerrighed / K1OM OS   │
                │ processes / memory      │
                │ scheduler / VFS / net   │
                │ Mesa / OpenSWR / Zink   │
                │ proxied /dev devices    │
                └────────────┬────────────┘
                             │
                    Kerrighed fabric
                      ╱             ╲
            ┌────────▼──────┐ ┌─────▼─────────┐
            │ Xeon Phi KNC  │ │ Xeon Phi KNC │
            │      #1       │ │      #2       │
            │ CPU + RAM     │ │ CPU + RAM     │
            └───────────────┘ └───────────────┘

                             │
                           SCIF
                      control + RMA/DMA
                             │
                ┌────────────▼────────────┐
                │     PhiWeave Host       │
                │ physical-device broker │
                └────────────┬────────────┘
                             │
           ┌────────┬────────┼───────┬────────┐
           ▼        ▼        ▼       ▼        ▼
          GPU     NVMe     USB     Audio     ACPI
                  SATA
```

## Defining principle

Distribution is not an application feature. It is an operating-system feature.

Normal applications should not need to know which KNC node executes their
threads, where their pages physically reside, or whether a block device, GPU,
USB controller or audio device is physically attached to the host.

## Initial components

This meta-repository documents the overall system. Implementation work is
expected to be split into focused repositories such as:

- `phiweave-kernel` — Kerrighed + K1OM kernel
- `phiweave-host` — x86_64 host kernel and device backends
- `phiweave-proxy` — shared SCIF device-proxy ABI and transport
- `phiweave-userspace` — system services and administration
- `phiweave-rootfs` — root filesystem and build integration
- `phiweave-toolchain` — K1OM GCC/binutils packaging
- `phiweave-graphics` — Mesa/OpenSWR/Zink integration
- `phiweave-ai` — future AI system layer and policy tooling

See `Documentation/` for the architecture, roadmap and design principles.
