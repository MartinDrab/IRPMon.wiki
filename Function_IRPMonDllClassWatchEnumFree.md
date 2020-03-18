# IRPMonDllClassWatchEnumFree function

## Summary

Releases array of watched classes returned by the [IRPMonDllClassWatchEnum](Function_IRPMonDllClassWatchEnum) routine.


## Definition

```c
void cdecl IRPMonDllClassWatchEnumFree(
    const long _CLASS_WATCH_RECORD* Array,
    const long System.UInt32 Count
   );
```

## Parameters

### Array


Address of the array returned in the first argument of the [IRPMonDllClassWatchEnum](Function_IRPMonDllClassWatchEnum) function.


### Count


Number of elements in the array.


## See also

* [IRPMonDllClassWatchEnum](Function_IRPMonDllClassWatchEnum)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

