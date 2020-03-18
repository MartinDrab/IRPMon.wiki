# IRPMonDllSnapshotFree function

## Summary

 Frees a given snapshot of drivers and their devices.


## Definition

```c
void cdecl IRPMonDllSnapshotFree(
    const long _IRPMON_DRIVER_INFO** DriverInfo,
    const long System.UInt32 Count
   );
```

## Parameters

### DriverInfo


An array of pointers to [IRPMON_DRIVER_INFO](Type__IRPMON_DRIVER_INFO) structures, each
containing information about one driver and its devices. Address of the array
is returned in the first parameter of a call to the [IRPMonDllSnapshotRetrieve](Function_IRPMonDllSnapshotRetrieve)
function.


### Count


Number of entries in the array. This value is returned in the second parameter
of the [IRPMonDllSnapshotRetrieve](Function_IRPMonDllSnapshotRetrieve) call.


## See also

* [IRPMON_DRIVER_INFO](Type__IRPMON_DRIVER_INFO)
* [IRPMonDllSnapshotRetrieve](Function_IRPMonDllSnapshotRetrieve)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

