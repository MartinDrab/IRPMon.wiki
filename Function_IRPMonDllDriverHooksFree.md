# IRPMonDllDriverHooksFree function

## Summary

Frees information returned by the [IRPMonDllDriverHooksEnumerate](Function_IRPMonDllDriverHooksEnumerate) function


## Definition

```c
void cdecl IRPMonDllDriverHooksFree(
    const long _HOOKED_DRIVER_UMINFO* HookedDrivers,
    const long System.UInt32 Count
   );
```

## Parameters

### HookedDrivers


Address of an array of  [HOOKED_DRIVER_UMINFO](Type__HOOKED_DRIVER_UMINFO) structures.The array is returned in the first argument in a call to the [IRPMonDllDriverHooksEnumerate](Function_IRPMonDllDriverHooksEnumerate) function.


### Count


Number of elements in the array.


## See also

* [HOOKED_DRIVER_UMINFO](Type__HOOKED_DRIVER_UMINFO)
* [IRPMonDllDriverHooksEnumerate](Function_IRPMonDllDriverHooksEnumerate)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

