# Repository Layout

PhiWeave should be developed as a family of repositories rather than forcing
all layers into the Kerrighed kernel tree.

```text
phiweave-os          meta repository, architecture and roadmap
phiweave-kernel      Kerrighed + K1OM kernel
phiweave-host        x86_64 host kernel / MIC / SCIF backends
phiweave-proxy       shared SCIF device ABI and proxy core
phiweave-userspace   system services, management and policy
phiweave-rootfs      rootfs build and packaging
phiweave-toolchain   K1OM GCC/binutils and build tooling
phiweave-graphics    Mesa/OpenSWR/Zink/device scheduling
phiweave-ai          AI coordinator, action API and policy layer
```

The existing Kerrighed Linux 3.10 port remains an implementation repository.
This meta-repository should reference it, not absorb its porting history.

The split intentionally separates:

- correctness-critical kernel work
- host hardware integration
- device transport ABI
- userspace policy
- graphics
- AI/autonomic behavior

That separation also allows future replacement of Kerrighed internals without
changing the overall PhiWeave architecture.
