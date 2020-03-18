# IRPMonDllClassWatchUnregister function

## Summary

Stops watching a given device setup class from specific filter position.


## Definition

```c
void cdecl IRPMonDllClassWatchUnregister(
    const long System.Char* ClassGuid,
    const long System.Byte UpperFilter,
    const long System.Byte Beginning
   );
```

## Parameters

### ClassGuid


GUID of the device setup class, in its string form. Must match the value specified during registration.


### UpperFilter


Type of the filter to uninstall. Must match the value specified during registration.


### Beginning


Position of the filter to uninstall. Must match the value specified during registration.


## Return Value


Returns one of the following values:

| Value | Description |
|---|---|
| ERROR_SUCCESS | The specified filter has been uninstalled successfully. |
| Other | An error occurred. |


## Remarks


Look at the Remarks section for [IRPMonDllClassWatchRegister](Function_IRPMonDllClassWatchRegister) to get more details
about the usefulness of class watching. 


## See also

* [IRPMonDllClassWatchRegister](Function_IRPMonDllClassWatchRegister)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

