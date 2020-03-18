# IRPMonDllDriverStartMonitoring function

## Summary

Starts monitoring of a driver.


## Definition

```c
void cdecl IRPMonDllDriverStartMonitoring(
    const long System.Void* Driverhandle
   );
```

## Parameters

### Driverhandle


Handle to the hooked driver, returned by a call to the
[IRPMonDllHookDriver](Function_IRPMonDllHookDriver) function.


## Return Value


| Value | Description |
|---|---|
| ERROR_SUCCESS | The monitoring has successfully started.Events detected by the IRPMon driver are being stored into the event queue. |
| ERROR_INVALID_HANDLE | The handle supplied in the parameter is not valid. |
| Other | An error has occurred. |


## Remarks




The routine effectively hooks the driver which means it places hooks inside its DRIVER_OBJECT
structure. From this time, the IRPMon driver starts receiving notifications from these hooks.





Monitoring, enabled by this routine, can be stopped by a call to the [IRPMonDllDriverStopMonitoring](Function_IRPMonDllDriverStopMonitoring)
function..




## See also

* [IRPMonDllDriverStopMonitoring](Function_IRPMonDllDriverStopMonitoring)
* [IRPMonDllHookDriver](Function_IRPMonDllHookDriver)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

