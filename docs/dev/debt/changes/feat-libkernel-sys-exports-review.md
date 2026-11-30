# libkernel_sys

## add Functional

- [716 libkernel mirror forwards](../../../core/libs/prx/libkernel_sys/Forwards.cpp) (libkernel_sys) - call the libkernel provider of the same NID through its `_nid_no_patch` alias, so a patched libkernel_sys never imports a NID it also exports. Firmware 4.03's `libkernel_sys` shares 1,234 function NIDs with `libkernel`; after normalising module-relative branch and RIP-relative displacements their bodies are identical, so the mirror forwards stand in for bodies that are only relocation-different. Behaviour, errno forms and limits are the providers' and their debt entries apply. Prototypes come from our own libkernel declarations, not from the console. NID `Jrs7UUkGOFo` is an unnamed firmware export aliased to `sceCoredumpGetStopInfoGpu_Agc` through `APS5_EXPORT`. Closes when: measured against the console's `libkernel_sys`.
- [sceKernelGetPrefixVersion and sceKernelIccGetThermalAlert](../../../core/libs/prx/libkernel_sys/Export.cpp) (libkernel_sys) - throw through `NotImplemented_nid_no_patch` and return 0, matching the libkernel_web stubs of the same names; their libkernel providers are absent and console behaviour is unmeasured.
