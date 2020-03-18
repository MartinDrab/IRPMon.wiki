# IRPMonDllDriverNameWatchEnumFree function

## Summary

Releases array of watched classes returned by the [IRPMonDllDriverNameWatchEnum](Function_IRPMonDllDriverNameWatchEnum) routine.


## Definition

```c
void cdecl IRPMonDllDriverNameWatchEnumFree(
    const long _DRIVER_NAME_WATCH_RECORD* Array,
    const long System.UInt32 Count
   );
```

## Parameters

### Array


Address of the array returned in the first argument of the [IRPMonDllDriverNameWatchEnum](Function_IRPMonDllDriverNameWatchEnum) function.


### Count


Number of elements in the array.


## See also

* [IRPMonDllDriverNameWatchEnum](Function_IRPMonDllDriverNameWatchEnum)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

