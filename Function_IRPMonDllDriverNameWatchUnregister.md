# IRPMonDllDriverNameWatchUnregister function

## Summary

Stops watching for driver with given name.


## Definition

```c
void cdecl IRPMonDllDriverNameWatchUnregister(
    const long System.Char* DriverName
   );
```

## Parameters

### DriverName


Name of the driver that should not be watched for anymore.


## Return Value


One of the following values may be returned:

| Value | Description |
|---|---|
| ERROR_SUCCESS | The IRPMon driver is no longer watching for the given driver. |
| Other | An error occurred. |


## Remarks




The driver name specified in the DriverName must be an absolute name
in the Object Manager namespace. In other words, it should usually contain the \Driver\ or
\FileSystem\ prefix.





This routine is exact opposite to [IRPMonDllDriverNameWatchRegister](Function_IRPMonDllDriverNameWatchRegister) one.




## See also

* [IRPMonDllDriverNameWatchRegister](Function_IRPMonDllDriverNameWatchRegister)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

