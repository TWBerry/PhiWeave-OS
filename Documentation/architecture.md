# PhiWeave OS Architecture

## System boundary

A conventional operating system runs on the CPU that directly owns most of the
machine's hardware. PhiWeave moves the visible operating-system boundary above
a physically distributed machine.

```text
Application
        |
        v
Kerrighed / K1OM
        |
        v
virtual view of one computer
        |
        +----------------------+----------------------+
        | local KNC resources  | host hardware       |
        | CPU + memory         | through SCIF proxy  |
        +----------------------+----------------------+
```

Applications should not need to know where the physical device or compute
resource resides.

## Compute and memory

Kerrighed is responsible for the single-system-image abstraction across the KNC
nodes:

- distributed CPUs
- processes
- memory
- scheduling
- process migration
- distributed kernel services

Higher layers should treat Kerrighed as one compute environment, rather than
addressing individual Phi cards directly.

## PhiWeave Host

The x86_64 host is a physical-infrastructure broker rather than the primary
user-visible computer. It is expected to provide:

- MIC/X100 PCIe support
- SCIF
- RMA/DMA
- physical storage
- GPU access
- USB
- audio
- selected ACPI/platform services
- backend implementations for virtual devices exposed to the KNC system

## Device Proxy Core

PhiWeave should avoid a completely independent protocol for every device class.

```text
              PhiWeave Device Proxy Core
                         |
           +-------------+-------------+
           |             |             |
         block          GPU           USB ...
           |             |             |
           +-------------+-------------+
                         |
                 common message ABI
                         |
                        SCIF
                   control + RMA
```

Shared infrastructure should cover discovery, capability negotiation,
open/close, request IDs, asynchronous completion, errors, buffer registration,
RMA descriptors, fences/events, hotplug and protocol versioning.

## Storage and root filesystem

The KNC system can boot from a small initramfs, initialize SCIF, discover a
host-backed block device, mount the real root filesystem and switch root.

Storage may physically reside on host NVMe, SATA, an image file, or another
host-managed backend.

## USB and audio

The preferred USB design is a virtual host controller rather than one proxy per
USB class. Linux USB class drivers then remain on the KNC side.

Audio should appear as a normal ALSA device. Large PCM buffers are natural RMA
candidates while control and completion messages use the proxy control path.

## Platform services

Host ACPI tables must not simply be copied to KNC because they describe a
different physical machine. PhiWeave should expose selected services such as
shutdown, reboot, thermal information, hotplug events, power information and
platform telemetry.

## Graphics

OpenSWR should run as one renderer inside the Kerrighed compute environment.
It should not know whether Kerrighed schedules work on KNC #1 or KNC #2.

A second path can expose a host GPU through a DRM/Vulkan proxy and Zink.

```text
                         OpenGL app
                             |
                            Mesa
                             |
                      graphics layer
                       /           \
                      v             v
                  OpenSWR          Zink
                     |              |
                 Kerrighed        Vulkan
                                    |
                                /dev/dri/*
                                    |
                                   SCIF
                                    |
                                 host GPU
```

The graphics scheduler should be device-agnostic and reason about backend
capabilities, load, synchronization and measured performance instead of
hard-coding physical device identities.
