# PhiWeave OS Roadmap

This roadmap preserves the staged-development principle already established for
the project: every phase should have a concrete exit criterion and leave a
working checkpoint.

| Phase | Goal | Exit criterion |
|---|---|---|
| 0 | x86_64 baseline | stable kernel build with no critical porting warnings |
| 1 | First QEMU boot | initramfs reaches a shell |
| 2 | K1OM toolchain | GCC/binutils generate valid `EM_K1OM` ELF |
| 3 | K1OM architecture port | minimal `ARCH=k1om` kernel links |
| 4 | K1OM boot | early console, `start_kernel()`, initramfs on real KNC |
| 5 | Kerrighed on x86_64 | two QEMU nodes form a single-system-image cluster |
| 6 | Kerrighed on K1OM | multiple KNC nodes operate as one Kerrighed system |
| 7 | SCIF transport | host ↔ KNC messaging and RMA work |
| 8 | PhiWeave Host | modern x86_64 host kernel provides MIC/SCIF backend framework |
| 9 | Device Proxy Core | common discovery, requests, RMA, events, fences and hotplug |

## Following layers

After the transport and proxy core are stable, development proceeds toward
host-backed block/rootfs, USB, audio, DRM/GPU proxying, graphics orchestration,
system services and AI/autonomic control.

The exact ordering beyond the foundational phases should remain adjustable
based on hardware availability and what runtime validation exposes.

## qemu-k1om

K1OM emulation remains useful as a future development accelerator, but must not
become a prerequisite for early correctness work if real hardware and the
x86_64 Kerrighed baseline provide faster validation.
