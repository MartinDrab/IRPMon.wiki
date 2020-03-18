# IRPMonDllDriverNameWatchEnum function

## Summary

Enumerates names of drivers on the watch list.


## Definition

```c
void cdecl IRPMonDllDriverNameWatchEnum(
    const long _DRIVER_NAME_WATCH_RECORD** Array,
    const long System.UInt32 *Count
   );
```

## Parameters

### Array


Address of variable that receives an array of [DRIVER_NAME_WATCH_RECORD](Type__DRIVER_NAME_WATCH_RECORD) structures,
each containing information about one watched driver name.


### Count


Address of variable that receives number of elements in the array.


## Return Value


One of the following values may be returned:

| Value | Description |
|---|---|
| ERROR_SUCCESS | The Array and Count arguments contain information about watched driver names. |
| Other | An error occurred. |


## Remarks


Release the array returned by this routine by calling
the [IRPMonDllDriverNameWatchEnumFree](Function_IRPMonDllDriverNameWatchEnumFree) routine.


## See also

* [DRIVER_NAME_WATCH_RECORD](Type__DRIVER_NAME_WATCH_RECORD)
* [IRPMonDllDriverNameWatchEnumFree](Function_IRPMonDllDriverNameWatchEnumFree)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

