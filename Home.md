# NDC API Documentation

> Based on `include/ndc.h`

Welcome to the NDC API documentation. This wiki covers everything you need to develop applications that offload computation to NDC (Near-Data Computing) devices.

-----

## Table of Contents

### [1. NDC API Reference](https://github.com/SamsungDS/SamsungNDC/wiki/1.-NDC-API-Reference)

Complete API reference including typedefs, enumerations, and function signatures.

- [Typedefs](https://github.com/SamsungDS/SamsungNDC/wiki/1.-NDC-API-Reference#11-typedefs) — `NDCcontext`, `NDCdevice`, `NDCmodule`, `NDCfunction`, etc.
- [Enumerations](https://github.com/SamsungDS/SamsungNDC/wiki/1.-NDC-API-Reference#12-enumerations) — `NDCresult_enum`, `NDCdevice_attr_enum`
- [Functions](https://github.com/SamsungDS/SamsungNDC/wiki/1.-NDC-API-Reference#13-functions) — all 17 NDC API functions with parameters and return codes

### [2. Getting Started with NDC API](https://github.com/SamsungDS/SamsungNDC/wiki/2.-Getting-Started-with-NDC-API)

Step-by-step guide to using the NDC API, from platform initialization through resource cleanup.

- Platform initialization and device discovery
- Context and module creation
- Kernel loading and function retrieval
- Memory allocation, CPU cache flushing, and address translation
- Kernel launch and resource release
- Error exception handling

### [3. Kernel Implementation Guide](https://github.com/SamsungDS/SamsungNDC/wiki/3.-Kernel-Implementation-Guide)

How to write kernels that run on the NDC device, including argument mapping with `MMAP_KERNEL_ARGS` and cache synchronization.

- Defining kernel arguments
- Writing the kernel `main()` function
- Memory mapping and cleanup

-----

## Quick Reference

|Task |Function |
|-----------------------|-------------------------------------------------------------|
|Initialize the platform|`ndcInitPlatform()` |
|Discover devices |`ndcGetDeviceCount()`, `ndcGetDevice()`, `ndcGetDeviceName()`|
|Manage contexts |`ndcCreateContext()`, `ndcSetContext()`, `ndcDeleteContext()`|
|Load kernels |`ndcCreateModule()`, `ndcLoadModule()`, `ndcGetFunc()` |
|Manage device memory |`ndcMemAlloc()`, `ndcMemFree()`, `ndcMemGetInfo()` |
|Synchronize and address|`ndcMemFlushCpuCache()`, `ndcMemGetDevicePointer()` |
|Launch kernels |`ndcLaunchFunc()` |