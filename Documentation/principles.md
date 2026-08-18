# Design Principles

1. **One computer, physically distributed.**
   Applications should see normal Linux abstractions, not cluster plumbing.

2. **Distribution belongs below applications.**
   CPU, memory and device placement are operating-system responsibilities.

3. **Kerrighed is a mechanism, not the product identity.**
   PhiWeave should preserve useful distributed semantics while remaining free to
   evolve beyond historical Kerrighed internals.

4. **SCIF is infrastructure, not an application API.**
   Normal programs should use ordinary block, DRM, USB, ALSA and other Linux
   interfaces.

5. **The host is a broker, not the main computer.**
   Physical host hardware is surfaced into the KNC system as services/devices.

6. **Behavioral equivalence before optimization.**
   During the Kerrighed restoration phase, correctness and completeness take
   priority over performance changes.

7. **Measure before optimizing.**
   KRGRPC, KDDM, KerMM and hotplug optimizations require instrumentation and
   reproducible baselines.

8. **AI uses constrained actions, not unrestricted root.**
   System control should flow through explicit capabilities and verifiable
   operations.

9. **Hardware identity should not leak upward unnecessarily.**
   Schedulers and graphics/device policy should operate on capabilities and
   measured characteristics.

10. **Every development phase needs an exit criterion.**
    Keep working checkpoints and avoid large unvalidated architectural jumps.
