# NDC API Documentation

> Based on `include/ndc.h`

-----

## Table of Contents

1. [NDC API Reference](#1-ndc-api-reference)
- [Typedefs](#11-typedefs)
- [Enumerations](#12-enumerations)
- [Functions](#13-functions)
1. [Getting Started with NDC API](#2-getting-started-with-ndc-api)
1. [Kernel Implementation Guide](#3-kernel-implementation-guide)

-----

## 1. NDC API Reference

### 1.1 Typedefs

|Typedef |Definition |
|----------------|-------------------------------------------------|
|`NDCresult` |`typedef enum NDCresult_enum NDCresult` |
|`NDCdevice_attr`|`typedef enum NDCdevice_attr_enum NDCdevice_attr`|
|`NDCdevice` |`typedef unsigned int NDCdevice` |
|`NDCcontext` |`typedef struct NDCctx_st *NDCcontext` |
|`NDCmodule` |`typedef struct NDCmod_st *NDCmodule` |
|`NDCfunction` |`typedef struct NDCfunc_st *NDCfunction` |

#### 1.1.1 `NDCcontext`

```c
typedef struct NDCctx_st* NDCcontext
```

Defines a pointer type to the struct `NDCctx_st` that defines the context of an NDC device. The context maps the host process to an NDC device one-to-one and connects them, and by setting up an environment where memory allocation and task offloading are possible, it enables the host process to use that NDC device.

The host process can create a new context via `ndcCreateContext()` and can remove a context that is no longer needed via `ndcDeleteContext()`. If you are using multiple NDC devices, use `ndcSetContext()` to select which device’s context you will work with.

#### 1.1.2 `NDCdevice`

```c
typedef unsigned int NDCdevice
```

Defines the `unsigned int` type as an NDC device identifier and uses it when identifying one or more NDC devices.

#### 1.1.3 `NDCdevice_attr`

```c
typedef enum NDCdevice_attr_enum NDCdevice_attr
```

Defines an enumeration type to describe the attributes of an NDC device.

#### 1.1.4 `NDCfunction`

```c
typedef struct NDCfunc_st* NDCfunction
```

Defines a pointer type for the struct `NDCfunc_st` that defines a kernel function to be executed on the NDC device. The host process can select the kernel function to offload computation to the NDC device via `ndcGetFunc()`, and can pass the kernel function’s parameters to the NDC device and execute the kernel function via `ndcLaunchFunc()`.

#### 1.1.5 `NDCmodule`

```c
typedef struct NDCmod_st* NDCmodule
```

Defines a pointer type for the struct `NDCmod_st` that defines a module of the NDC device. The host process can create a module through `ndcCreateModule()`, and can load a kernel binary file that will be executed on the NDC device into the module via `ndcLoadModule()`. A single kernel binary file can include multiple kernel functions.

#### 1.1.6 `NDCresult`

```c
typedef enum NDCresult_enum NDCresult
```

Defines an enum type for the `enum NDCresult_enum` that describes the result of executing NDC API functions. All NDC API functions return `NDC_SUCCESS` when execution completes normally, and `NDC_ERROR_*` when an error occurs.

-----

### 1.2 Enumerations

#### 1.2.1 `NDCdevice_attr_enum`

|Enumerator |Value|Description |
|----------------------------|-----|-------------------------------|
|`NDC_DEVICE_ATTRIBUTE_PCIID`|0 |Attribute describing the PCI ID|
|`NDC_DEVICE_ATTRIBUTE_MAX` |1 |Number of attributes |

#### 1.2.2 `NDCresult_enum`

|Enumerator |Value|Description |
|-----------------------------|-----|----------------------------------------|
|`NDC_SUCCESS` |0 |NDC API successfully completed |
|`NDC_ERROR_INVALID_VALUE` |1 |Invalid value used |
|`NDC_ERROR_OUT_OF_MEMORY` |2 |Dynamic memory allocation failed |
|`NDC_ERROR_NOT_INITIALIZED` |3 |NDC API called before the initialization|
|`NDC_ERROR_DEINITIALIZED` |4 |NDC API called before load NDC driver |
|`NDC_ERROR_ITEM_NOT_FOUND` |5 |There is no matching item |
|`NDC_ERROR_ALREADY_ACTIVATED`|6 |Kernel activation duplicated |
|`NDC_ERROR_ACTIVATION_FAILED`|7 |Kernel activation failed |
|`NDC_ERROR_DEVICE_BUSY` |8 |The device is already in use |
|`NDC_ERROR_UNKNOWN` |999 |Unknown error occurred |

-----

### 1.3 Functions

#### 1.3.1 `ndcCreateContext()`

```c
NDCresult ndcCreateContext(
NDCcontext *pctx,
unsigned int flags,
NDCdevice dev
)
```

Creates a new context for using an NDC device, adds the created context to the global context list, and returns the address of that context to the host process.

**Parameters**

- `pctx`: pointer variable that receives the address of the created context to be passed to the host process
- `flags`: option flags to apply when creating the context
- `dev`: identifier of the NDC device that the host process wishes to use

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS` and stores the address of the newly created context in `pctx` to deliver to the host process for using the NDC device `dev`. If it fails, it returns an appropriate `NDC_ERROR` according to the error type.

|Return Code |Description |
|--------------------------|---------------------------------------------------------------------------------|
|`NDC_SUCCESS` |Context creation complete |
|`NDC_ERROR_INVALID_VALUE` |NDC device identifier `dev` is invalid or there is no region matching that device|
|`NDC_ERROR_ITEM_NOT_FOUND`|`ndc.conf` configuration file does not exist |
|`NDC_ERROR_UNKNOWN` |Unable to open `ndc.conf` configuration file |
|`NDC_ERROR_OUT_OF_MEMORY` |Attempted to create a new context but exceeded the maximum number of contexts |

#### 1.3.2 `ndcCreateModule()`

```c
NDCresult ndcCreateModule(
NDCcontext ctx,
NDCmodule *module
)
```

Creates a new module in the context and adds the created module to the global module list, then returns the address of the module to the host process.

**Parameters**

- `ctx`: the context that requested creation of a new module
- `module`: pointer variable that receives the address of the created module to be passed to the host process

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, a new module is created in the context `ctx`, and the address of the created module is stored in `module` and passed to the host process. If it fails, it returns `NDC_ERROR_OUT_OF_MEMORY`.

|Return Code |Description |
|-------------------------|----------------------------------------------|
|`NDC_SUCCESS` |Module creation completed |
|`NDC_ERROR_OUT_OF_MEMORY`|Cannot add new module due to global slot limit|

#### 1.3.3 `ndcDeleteContext()`

```c
NDCresult ndcDeleteContext(
NDCcontext ctx
)
```

Removes the context from the global context list and releases all resources associated with the context.

**Parameters**

- `ctx`: the context to be removed

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, and the context `ctx` is removed from the global context list with all associated resources released. If it fails, it returns `NDC_ERROR_ITEM_NOT_FOUND`.

|Return Code |Description |
|--------------------------|----------------------------------------------------------|
|`NDC_SUCCESS` |Context removal completed |
|`NDC_ERROR_ITEM_NOT_FOUND`|No entry corresponding to `ctx` in the global context list|

#### 1.3.4 `ndcGetDevice()`

```c
NDCresult ndcGetDevice(
NDCdevice *dev,
int dev_id
)
```

Retrieves the NDC device corresponding to the NDC device index and returns the NDC device identifier to the host process.

**Parameters**

- `dev`: pointer variable through which the NDC device identifier is passed to the host process
- `dev_id`: the NDC device index to be retrieved

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, finds the NDC device corresponding to `dev_id`, and returns the device identifier via `dev`.

|Return Code |Description |
|-------------|-------------------------------------|
|`NDC_SUCCESS`|Successfully retrieved the NDC device|

#### 1.3.5 `ndcGetDeviceCount()`

```c
NDCresult ndcGetDeviceCount(
int *count
)
```

Retrieves the total number of NDC devices mounted on the current system.

**Parameters**

- `count`: a pointer variable that delivers the total number of NDC devices mounted on the current system to the host process

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS` and delivers the total number of NDC devices mounted on the system to the host process via `count`.

|Return Code |Description |
|-------------|------------------------------------------------|
|`NDC_SUCCESS`|Successfully retrieved the number of NDC devices|

#### 1.3.6 `ndcGetDeviceCpuUtil()`

```c
NDCresult ndcGetDeviceCpuUtil(
float *util,
NDCdevice dev
)
```

Retrieves the CPU usage of the NDC device and returns it.

**Parameters**

- `util`: variable that stores the CPU usage of the NDC device as a floating-point value
- `dev`: NDC device identifier

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, and the CPU usage of the NDC device corresponding to the NDC device identifier `dev` is passed to the host process via `util`. If it fails, it returns an appropriate `NDC_ERROR` according to the type of error.

|Return Code |Description |
|-------------------------|--------------------------------------|
|`NDC_SUCCESS` |NDC device CPU usage return completed |
|`NDC_ERROR_INVALID_VALUE`|NDC device identifier `dev` is invalid|
|`NDC_ERROR_OUT_OF_MEMORY`|Dynamic memory allocation failed |
|`NDC_ERROR_UNKNOWN` |Unknown error occurred |

#### 1.3.7 `ndcGetDeviceName()`

```c
NDCresult ndcGetDeviceName(
NDCdevice dev,
char *name,
int len
)
```

Returns the name (path) of the NDC device corresponding to the NDC device identifier.

**Parameters**

- `dev`: NDC device identifier
- `name`: variable that stores the name of the NDC device corresponding to the NDC device identifier as a string
- `len`: maximum size of the buffer used to store the NDC device name

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, and the name of the device corresponding to the NDC device identifier `dev` is stored in the string `name` and passed to the host process. If it fails, it returns `NDC_ERROR_INVALID_VALUE`.

|Return Code |Description |
|-------------------------|-------------------------------------------------------------------------------------------------------------|
|`NDC_SUCCESS` |Successfully retrieved NDC device |
|`NDC_ERROR_INVALID_VALUE`|The buffer size `len` for storing the NDC device’s name is invalid, or the device identifier `dev` is invalid|

#### 1.3.8 `ndcGetFunc()`

```c
NDCresult ndcGetFunc(
NDCmodule mod,
const char *name,
NDCfunction *func
)
```

Returns one of the functions bound to a module by looking up with the function name.

**Parameters**

- `mod`: module identifier
- `name`: name of the function to retrieve among the several functions bound to the module
- `func`: variable that stores the pointer to the function to be returned

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, and the pointer to the function corresponding to `name` among the functions bound to module `mod` is stored in `func` and passed to the host process. If it fails, it returns `NDC_ERROR_ITEM_NOT_FOUND`.

|Return Code |Description |
|--------------------------|---------------------------------------|
|`NDC_SUCCESS` |Successfully retrieved the NDC function|
|`NDC_ERROR_ITEM_NOT_FOUND`|No function bound to module `mod` |

#### 1.3.9 `ndcInitPlatform()`

```c
NDCresult ndcInitPlatform(void)
```

Initializes the NDC device in the following order so that the NDC device can be used:

1. Check if the `/etc/ndc.conf` file exists
1. Determine the number of NDC devices mounted on the current system and store it in the global variable `devcnt`
1. Register memory region information via IOCTL

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, indicating that the initialization for using the NDC device is finished. If it fails, it returns `NDC_ERROR_UNKNOWN`.

|Return Code |Description |
|-------------------|------------------------------------------------------|
|`NDC_SUCCESS` |Initialization work completed for using the NDC device|
|`NDC_ERROR_UNKNOWN`|An unexpected error occurs at any stage |

#### 1.3.10 `ndcLaunchFunc()`

```c
NDCresult ndcLaunchFunc(
NDCfunction func,
void *args
)
```

Receives the arguments required for the kernel function from the host process and launches the kernel function.

**Parameters**

- `func`: kernel function identifier
- `args`: pointer variable referring to the arguments of the kernel function

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, and the kernel function completes operation in the order of load → activate → execute steps. If it fails, it returns an appropriate `NDC_ERROR` according to the type of error.

|Return Code |Description |
|-------------------------|----------------------------------------------------------------------------------------|
|`NDC_SUCCESS` |Kernel function load → activation → execution completed successfully |
|`NDC_ERROR_INVALID_VALUE`|The kernel function identifier `func` is invalid |
|`NDC_ERROR_DEVICE_BUSY` |When the NDC device is already in use, any of the load, activate, or execute steps fails|
|`NDC_ERROR_UNKNOWN` |An unknown error occurs during load, activation, or execution |

#### 1.3.11 `ndcLoadModule()`

```c
NDCresult ndcLoadModule(
NDCmodule module,
const char *fname
)
```

Loads an executable kernel binary file into a module and binds the kernel functions defined in the kernel binary file to the module.

**Parameters**

- `module`: module identifier
- `fname`: name of the kernel binary file to load into the module (file path)

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS` and all kernel functions in the kernel binary file `fname` are bound to the module `module`. If it fails, it returns the appropriate `NDC_ERROR` according to the error type.

|Return Code |Description |
|-------------------------|-----------------------------------------------------------------------------------|
|`NDC_SUCCESS` |Kernel binary file load completed into module |
|`NDC_ERROR_INVALID_VALUE`|Module identifier `module` is invalid, or the kernel binary file `fname` is invalid|
|`NDC_ERROR_UNKNOWN` |Unknown error occurred |

#### 1.3.12 `ndcMemAlloc()`

```c
NDCresult ndcMemAlloc(
void **hptr,
size_t size
)
```

Allocates memory in the NDC device’s memory region and returns a pointer to that memory to the host process.

**Parameters**

- `hptr`: pointer variable that stores the address of the allocated memory
- `size`: variable that stores the size of the memory to be allocated

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, allocates memory of the specified size on the NDC device, and stores the allocated memory address in `hptr` to be passed to the host process. If it fails, it returns an appropriate `NDC_ERROR` according to the type of error.

|Return Code |Description |
|---------------------------|------------------------------------------------------------------------------------------|
|`NDC_SUCCESS` |Memory allocation completed successfully |
|`NDC_ERROR_NOT_INITIALIZED`|The context/memory region attempting allocation is not properly initialized |
|`NDC_ERROR_ITEM_NOT_FOUND` |The `/dev/ndc` file does not exist |
|`NDC_ERROR_UNKNOWN` |An unknown error occurs |
|`NDC_ERROR_INVALID_VALUE` |Allocates in an invalid memory region |
|`NDC_ERROR_OUT_OF_MEMORY` |The memory allocation fails or there is insufficient space to store allocation information|

#### 1.3.13 `ndcMemFlushCpuCache()`

```c
void ndcMemFlushCpuCache(
const void *hptr,
size_t size
)
```

Flushes the data from the CPU cache to the NDC device to synchronize.

**Parameters**

- `hptr`: a pointer variable that contains the starting address of the data to be exported to the NDC device memory
- `size`: a variable that stores the size of the data to be exported from the starting address

#### 1.3.14 `ndcMemFree()`

```c
NDCresult ndcMemFree(
void *hptr
)
```

Releases the memory allocated to the NDC device and removes the corresponding entry from the allocation information table.

**Parameters**

- `hptr`: pointer variable that points to the address of the memory to be released

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, and the memory at the address `hptr` is released from the NDC device. If it fails, it returns an appropriate `NDC_ERROR` according to the type of error.

|Return Code |Description |
|---------------------------|-----------------------------------------------------------------------------|
|`NDC_SUCCESS` |Memory deallocation completed successfully |
|`NDC_ERROR_NOT_INITIALIZED`|The context/memory region attempting deallocation is not properly initialized|
|`NDC_ERROR_ITEM_NOT_FOUND` |The `/dev/ndc` file does not exist |
|`NDC_ERROR_UNKNOWN` |An unknown error occurs |
|`NDC_ERROR_INVALID_VALUE` |Releases on an invalid memory region |

#### 1.3.15 `ndcMemGetDevicePointer()`

```c
NDCresult ndcMemGetDevicePointer(
void **dptr,
void *hptr
)
```

Translates the HVA (Host Virtual Address) to the NDC device’s DPA (Device Physical Address) and returns it.

**Parameters**

- `dptr`: pointer variable that stores the physical address of the NDC device
- `hptr`: variable that stores the host’s virtual address

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS` and returns the NDC device DPA `dptr` that corresponds to the HVA `hptr`. If it fails, it returns an appropriate `NDC_ERROR` according to the error type.

|Return Code |Description |
|---------------------------|----------------------------------------------------------------------------------------------------------|
|`NDC_SUCCESS` |Completed returning the NDC device physical address |
|`NDC_ERROR_NOT_INITIALIZED`|The context/memory region attempting to return the NDC device physical address is not properly initialized|
|`NDC_ERROR_ITEM_NOT_FOUND` |The `/dev/ndc` does not exist |
|`NDC_ERROR_UNKNOWN` |An unknown error occurs |
|`NDC_ERROR_INVALID_VALUE` |Translated the invalid HVA to NDC device DPA |

#### 1.3.16 `ndcMemGetInfo()`

```c
NDCresult ndcMemGetInfo(
uint64_t *total,
uint64_t *free
)
```

Returns the total memory capacity and the remaining memory size of the memory region of the currently used NDC device.

**Parameters**

- `total`: variable that stores the size of the total memory capacity
- `free`: variable that stores the size of the remaining memory capacity

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS`, and the host process can get the total memory size via `total` and the remaining memory size via `free` for the NDC device in use. If it fails, it returns an appropriate `NDC_ERROR` according to the type of error.

|Return Code |Description |
|---------------------------|--------------------------------------------------------------------------------------------|
|`NDC_SUCCESS` |Completed retrieval of total memory size and remaining memory size |
|`NDC_ERROR_NOT_INITIALIZED`|The context/memory region attempting to query memory information is not properly initialized|
|`NDC_ERROR_ITEM_NOT_FOUND` |The `/dev/ndc` file does not exist |
|`NDC_ERROR_UNKNOWN` |An unknown error occurs |
|`NDC_ERROR_INVALID_VALUE` |Query memory information on an invalid memory region |

#### 1.3.17 `ndcSetContext()`

```c
NDCresult ndcSetContext(
NDCcontext ctx
)
```

Activates a specific context that exists in the global context list. If you are using multiple NDC devices, use this API to select which device’s context you will work with.

**Parameters**

- `ctx`: Context identifier to be activated

**Returns**

If this function completes successfully, it returns `NDC_SUCCESS` and the context `ctx` is activated. If it fails, it returns `NDC_ERROR_INVALID_VALUE`.

|Return Code |Description |
|-------------------------|---------------------------------------------------------------------------------------------------------------|
|`NDC_SUCCESS` |Context activation complete |
|`NDC_ERROR_INVALID_VALUE`|The context identifier `ctx` is invalid, so there is no entry corresponding to `ctx` in the global context list|

-----