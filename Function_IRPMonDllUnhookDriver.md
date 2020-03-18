# IRPMonDllUnhookDriver function

## Summary

Unhooks a given driver.


## Definition

```c
void cdecl IRPMonDllUnhookDriver(
    const long System.Void* HookHandle
   );
```

## Parameters

### HookHandle

Handle to the hooked driver.


## Return Value


| Value | Description |
|---|---|
| ERROR_SUCCESS | The driver has been unhooked successfully. |
| ERROR_INVALID_HANDLE | The handle specified in the DriverHandle parameter is invalid. |
| Other | An error occurred. |



## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

