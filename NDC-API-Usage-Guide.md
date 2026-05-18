## 2. Getting Started with NDC API

This section describes how to use the NDC device utilizing the NDC API previously discussed. The NDC API provides all the necessary APIs required to offload computations to the NDC device, ranging from platform initialization, context creation and destruction, module creation and kernel loading, NDC device memory allocation and deallocation, CPU cache flushing for data synchronization, memory address translation for NDC device, and kernel argument passing and execution.

For detailed usage methods, please refer to each subsection below.

### 2.1 Platform Initialization

To use the NDC device, the developer must first configure the system so that the user process can use the NDC device. To do this, the developer must write the `/etc/ndc.conf` file. The method of finding the necessary information for the `/etc/ndc.conf` from the shell and writing `/etc/ndc.conf` is as follows. Alternatively, if the developer simply runs `scripts/dev_reg_map.sh`, `/etc/ndc.conf` is automatically generated.

```bash
$ cat /sys/bus/cxl/devices/region0/target0
decoder3.0

$ readlink -f /sys/bus/cxl/devices/decoder3.0
/sys/devices/platform/ACPI0017:00/root0/port2/endpoint3/decoder3.0

$ readlink -f /sys/bus/cxl/devices/endpoint3/uport
/sys/devices/pci0000:0c/0000:0c:00.0/0000:0d:00.0/mem0

$ ls /sys/devices/pci0000:0c/0000:0c:00.0/0000:0d:00.0/ | grep "ndc_mem*"
ndc_mem0.0
```

```ini
# /etc/ndc.conf
ndc_mem0.0 region0 # empty is not a space, tab
```

If the developer has completed writing `/etc/ndc.conf`, the developer simply calls `ndcInitPlatform()` to perform platform initialization before using the NDC device in the program as shown below. `ndcInitPlatform()` opens `/etc/ndc.conf`, checks the dax memory region, and registers it with the system to prepare for use.

The developer must receive the return value in the `NDCresult` variable and check it to ensure `ndcInitPlatform()` completed successfully. If the return value is not `NDC_SUCCESS`, the developer handles the error appropriately.

```c
NDCresult ret;

ret = ndcInitPlatform();
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to initialize platform\n");
return EXIT_FAILURE;
}
```

### 2.2 Retrieving the Number of NDC Devices

To retrieve the number of NDC devices currently mounted on the system before the developer uses an NDC device, the developer calls `ndcGetDeviceCount()`.

`ndcGetDeviceCount()` requires the following one argument:

1. The address of an integer variable to store the number of NDC devices as a return value.

The developer must store the return value in `NDCresult` variable and check it to ensure `ndcGetDeviceCount()` completed successfully. If the return value is not `NDC_SUCCESS`, the developer handles the error appropriately.

```c
NDCresult ret;
int dev_cnt;

ret = ndcGetDeviceCount(&dev_cnt);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to get device count\n");
return EXIT_FAILURE;
}
```

### 2.3 Getting an NDC Device

The developer calls `ndcGetDevice()` to use an NDC device.

`ndcGetDevice()` requires the following two arguments:

1. The address of the `NDCdevice` variable to store the NDC device identifier as a return value.
1. The integer variable to identify the NDC device the developer wishes to use. This index must be within the valid range of `0` to `N-1`, where `N` represents the number of NDC devices present in the system as retrieved by a prior call to `ndcGetDeviceCount()`.

The developer must store the return value in `NDCresult` variable and check it to ensure `ndcGetDevice()` completed successfully. If the return value is not `NDC_SUCCESS`, the developer handles the error appropriately.

```c
NDCresult ret;
NDCdevice dev;
int dev_idx = 0;

ret = ndcGetDevice(&dev, dev_idx);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to get device %d\n", dev_idx);
return EXIT_FAILURE;
}
```

### 2.4 Retrieving the Name of the NDC Device

The developer may need a way to identify which NDC device is currently in use. In this case, the developer can simply call `ndcGetDeviceName()`. Note that this function is not necessarily required for offloading operations to the NDC device.

`ndcGetDeviceName()` requires the following three arguments:

1. The `NDCdevice` variable to identify the NDC device.
1. A character type array (string) variable to store the NDC device name.
1. `MAX_NAME_LEN`, defined in `ndc.h`.

The string returned from `ndcGetDeviceName()` will be in the format `ndc_memX.0` (the same as the first column in `/etc/ndc.conf`).

```c
NDCresult ret;
NDCdevice dev;
char devname[MAX_NAME_LEN];

ret = ndcGetDeviceName(dev, devname, MAX_NAME_LEN);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to get device name\n");
return EXIT_FAILURE;
}
```

### 2.5 Creating a New NDC Context

If the desired NDC device has been obtained, the developer calls `ndcCreateContext()` to create a new NDC context for this device. The NDC context serves as an interface to enable the use of the various functions of the NDC device (e.g., memory allocation, kernel execution, etc.).

`ndcCreateContext()` requires the following three arguments:

1. The address of the `NDCcontext` variable to get the newly created context.
1. An unsigned integer type flag value.
1. The `NDCdevice` variable to identify the NDC device.

```c
NDCresult ret;
NDCcontext ctx;
unsigned int flag = 0;
NDCdevice dev;

ret = ndcCreateContext(&ctx, flag, dev);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to create context\n");
return EXIT_FAILURE;
}
```

### 2.6 Creating a New NDC Module on the NDC Context

To create the NDC module to load the kernel to be executed in the context, the developer calls `ndcCreateModule()`.

`ndcCreateModule()` requires the following two arguments:

1. The `NDCcontext` variable to identify the NDC context.
1. The address of the `NDCmodule` variable to get the newly created module.

If the program must terminate due to an error in this step, the developer must refer to [Section 2.16](#216-releasing-all-resources-on-error) and handle the exception appropriately.

```c
NDCresult ret;
NDCcontext ctx;
NDCmodule module;

ret = ndcCreateModule(ctx, &module);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to create module\n");
goto error_case;
}
```

### 2.7 Loading a New NDC Kernel on the NDC Module

If the module was created successfully, the developer must load the kernel to be executed on the NDC device into the NDC module. The developer can load a pre-written kernel, which has been created as a binary file, through `ndcLoadModule()`. (How to write a kernel is described in the [Kernel Implementation Guide](#3-kernel-implementation-guide).)

`ndcLoadModule()` requires the following two arguments:

1. The `NDCmodule` variable to identify the NDC module.
1. A constant character type array (string) variable storing the path of the kernel binary file to be loaded on this NDC module.

```c
NDCresult ret;
NDCmodule module;
const char *fname = "/path/to/ndc-api/kernel/binary";

ret = ndcLoadModule(module, fname);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to load kernel on module\n");
goto error_case;
}
```

### 2.8 Retrieving the Kernel Function from the NDC Kernel

The kernel loaded into the NDC module defines one or more kernel functions that perform various operations. To obtain a kernel function that the developer wants to use, the developer must call `ndcGetFunc()`.

`ndcGetFunc()` requires the following three arguments:

1. The `NDCmodule` variable to identify the NDC module.
1. A constant character type array (string) variable storing the name of the kernel function to be used.
1. The address of `NDCfunction` variable to get the kernel function.

```c
NDCresult ret;
NDCmodule module;
const char *func_name = "The Name of Your NDC Function";
NDCfunction func;

ret = ndcGetFunc(module, func_name, &func);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to get function: %s\n", func_name);
goto error_case;
}
```

### 2.9 Retrieving the NDC Device Memory Information

Before allocating data to be used for computation in the NDC device memory, the developer needs to check the total memory capacity of the NDC device being used and the current remaining memory capacity. In such cases, the developer can simply call `ndcMemGetInfo()`.

`ndcMemGetInfo()` requires the following two arguments:

1. The address of a `uint64_t` type variable to get the total memory capacity.
1. The address of a `uint64_t` type variable to get the remaining memory capacity.

```c
NDCresult ret;
uint64_t total, free;

ret = ndcMemGetInfo(&total, &free);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to get memory info\n");
goto error_case;
}
```

### 2.10 Allocating the NDC Device Memory

If the developer has checked the remaining memory capacity of the currently used NDC device, they can call `ndcMemAlloc()` to allocate memory of the desired size to the NDC device.

`ndcMemAlloc()` requires the following two arguments:

1. The address of any type pointer (this example uses `unsigned int`) to get the host pointer of the allocated NDC device memory. **This argument must be type-casted to `(void**)`.**
1. The `size_t` type variable to indicate the memory size to be allocated.

If memory allocation is completed successfully, the developer can read/write data to the NDC device memory using the host pointer and index.

```c
NDCresult ret;
unsigned int *arr_hptr;
size_t size = sizeof(int) * 1024;

ret = ndcMemAlloc((void**) &arr_hptr, size);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to allocate the memory in the NDC device\n");
goto error_case;
}

arr_hptr[0] = 1;
/* ... */
```

### 2.11 Flushing the CPU Cache for Data Synchronization

Even if the developer writes the necessary data to the allocated NDC device memory, the data write is not yet reflected in the NDC device memory, and the latest data is stored in the CPU cache only, requiring synchronization with the NDC device memory. At this time, the developer can call `ndcMemFlushCpuCache()` to flush the data stored in the CPU cache to the NDC device memory.

`ndcMemFlushCpuCache()` requires the following two arguments:

1. Any type pointer (this example uses `unsigned int`) to be flushed.
1. The `size_t` type variable to indicate the memory size to be flushed.

Typically, the value of the second argument should be the same as the memory size when the address is allocated.

```c
unsigned int *arr_hptr;
size_t size = sizeof(int) * 1024;

ndcMemFlushCpuCache(arr_hptr, size);
```

### 2.12 Translating the Host Pointer to the NDC Device Pointer

The pointer returned by `ndcMemAlloc()` is a host pointer that can only be used by the host processor. Therefore, this address cannot be used by the processor inside the NDC device that executes kernel functions. The developer can call `ndcMemGetDevicePointer()` to translate the host pointer to an NDC device pointer.

`ndcMemGetDevicePointer()` requires the following two arguments:

1. The address of `uint64_t` variable to get the NDC device pointer. **This argument must be type-casted to `(void**)`.**
1. Any type host pointer (this example uses `unsigned int`).

```c
NDCresult ret;
uint64_t arr_dptr;
unsigned int *arr_hptr;

ret = ndcMemGetDevicePointer((void**) &arr_dptr, arr_hptr);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to get NDC device pointer\n");
goto error_case;
}
```

### 2.13 Launching the Kernel Function

Now that the kernel function execution is ready to offload operations to the NDC device, the developer calls `ndcLaunchFunc()` to launch the kernel function.

`ndcLaunchFunc()` requires the following two arguments:

1. The `NDCfunction` variable to indicate the NDC function to be launched.
1. The NDC device pointer this kernel will use. **Note that the second argument must be only the NDC device pointer.**

```c
NDCresult ret;
NDCfunction func;
uint64_t arr_dptr;

ret = ndcLaunchFunc(func, (void*)arr_dptr);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to launch function\n");
goto error_case;
}
```

### 2.14 Releasing the NDC Device Memory

If the kernel function executes successfully and the NDC device is no longer in use, the developer must release the allocated NDC device memory by calling `ndcMemFree()`.

`ndcMemFree()` requires the following one argument:

1. Any type host pointer (this example uses `unsigned int`). **Only the host pointer returned at the time of allocation can be used as the argument.**

```c
NDCresult ret;
unsigned int *arr_hptr;

ret = ndcMemFree(arr_hptr);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to release the NDC memory\n");
return EXIT_FAILURE;
}
```

### 2.15 Releasing the NDC Context

If all allocated NDC device memory has been released, the developer must also release the context used by this program by calling `ndcDeleteContext()`.

`ndcDeleteContext()` requires the following one argument:

1. The `NDCcontext` variable to indicate this NDC context.

```c
NDCresult ret;
NDCcontext ctx;

ret = ndcDeleteContext(ctx);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to release the NDC context\n");
return EXIT_FAILURE;
}
```

### 2.16 Releasing All Resources on Error

If an NDC API function returns an error and the program must terminate, the developer must release all resources allocated to the program so far and then terminate the program. Therefore, the developer must input all allocated host pointers as arguments to `ndcMemFree()` when calling it to release all NDC device memory allocated to this program. If NDC device memory is not allocated, this step can be skipped. Similarly, developers must call `ndcDeleteContext()` with the `NDCcontext` variable as an argument to release the NDC context in use.

```c
NDCresult ret;
unsigned int *arr_hptr;
NDCcontext ctx;

ret = ANY_NDC_API_FUNCTIONS();
if (ret != NDC_SUCCESS) {
fprintf(stderr, "NDC ERROR\n");
goto error_case;
}

/* ... */

error_case:
ret = ndcMemFree(arr_hptr);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to release the NDC memory\n");
return EXIT_FAILURE;
}

ret = ndcDeleteContext(ctx);
if (ret != NDC_SUCCESS) {
fprintf(stderr, "Failed to release the NDC context\n");
return EXIT_FAILURE;
}

return EXIT_FAILURE;
```

-----

## 3. Kernel Implementation Guide

In this section, we introduce how to write a kernel that offloads computation to an NDC device using the NDC API. The key to kernel development is for the developer to appropriately use the `MMAP_KERNEL_ARGS` macro defined in `dev_kernel.h` so that the kernel arguments passed when calling `ndcLaunchFunc()` from the host can be utilized within the kernel.

We will explain how to use it through a simple example below. (This example is written based on using an Arm-based NDC device.)

### 3.1 Definition for Kernel Arguments

The developer must define kernel argument variables inside the kernel that are identical to the kernel arguments passed as parameters when calling `ndcLaunchFunc()` from the host, and map them to the kernel’s virtual address space.

For example, if the host passes a single `int` type variable, the kernel must also create and map an identical `int` type variable; and if the host bundles multiple data types into a struct and passes it, the kernel must define the same struct and create a variable of that struct to map it.

Below is an example showing the host passing a struct that has one `int` type member and one `uint64_t` type member. The `size` variable stores the size of the array allocated by the host, and the `array` variable stores the NDC device pointer to the `int` type array allocated by the host.

```c
struct kernel_args {
int size;
uint64_t array;
};
```

### 3.2 Main Function

The developer must explicitly define `DAX_PATH` so that the kernel can recognize the dax file path of the NDC device currently in use. For example, if the dax file path of the currently used NDC device is `/dev/dax0.0`, the developer writes it as a variable in the kernel’s main function as shown below and opens the dax device.

```c
const char *DAX_PATH = "/dev/dax0.0";
int fd = -1;

fd = open(DAX_PATH, O_RDWR | O_SYNC);
if (fd < 0) {
printf("Failed to open %s", DAX_PATH);
return EXIT_FAILURE;
}
```

When opening a dax device, the developer must parse the dax device’s offset from the kernel main function parameters and store it in the `args_addr` variable. Because this process is mandatory during kernel execution, the developer must include argument input validation as shown below.

```c
uint64_t args_addr = 0;

if (argc < 2) {
printf("Usage: %s <cxl memory offset>\n", argv[0]);
return EXIT_FAILURE;
}

args_addr = strtoull(argv[1], NULL, 0);
```

Now the developer must map the arguments stored by the host one by one using the `MMAP_KERNEL_ARGS` macro to match the previously defined `struct kernel_args` structure. As shown below, first map the struct variable, and then directly map the members of the struct that store pointers one more time.

The definition of the `MMAP_KERNEL_ARGS` macro is in `dev_kernel.h`, so the developer must include `dev_kernel.h` when writing the kernel in order to use it.

```c
#include "dev_kernel.h"

struct kernel_args *args = NULL, *aligned_args = NULL;
int *array, *aligned_array;

MMAP_KERNEL_ARGS(args, aligned_args, args_addr, sizeof(struct kernel_args), fd);
MMAP_KERNEL_ARGS(array, aligned_array, args->array, sizeof(int) * args->size, fd);
```

Once the mapping is completed as above, the developer can use the members of the `struct kernel_args args` variable inside the kernel as follows.

```c
int i;
for (i = 0; i < args->size; i++) {
args->array[i] = i;
}
```

As in the host case, if the NDC device has internal cache memory, the written value may be reflected only in the cache and not stored in the NDC device memory. In this situation, the developer can call `clflush()` defined in `dev_kernel.h` as shown below to synchronize.

```c
#include "dev_kernel.h"

clflush(array, sizeof(int) * args->size);
```

The developer must release all memory mappings used before termination. If necessary, first release the mappings of the kernel argument members, and finally release the mapping of the kernel argument structure variable. At this point, call `munmap()` from `sys/mman.h`.

```c
#include <sys/mman.h>

munmap(aligned_array, sizeof(int) * args->size);
munmap(aligned_args, sizeof(struct kernel_args));
```

If all mappings have been successfully released, the developer closes the opened dax file as shown below and terminates the main function normally.

```c
close(fd);
return 0;
```