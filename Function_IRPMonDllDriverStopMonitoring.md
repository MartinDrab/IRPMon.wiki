# IRPMonDllDriverStopMonitoring function

## Summary

Stops monitoring events related to a given driver.


## Definition

```c
void cdecl IRPMonDllDriverStopMonitoring(
    const long System.Void* Driverhandle
   );
```

## Parameters

### Driverhandle


Handle to the hooked driver (returned by a call to the [IRPMonDllHookDriver](Function_IRPMonDllHookDriver) routine).


## Return Value


| Value | Description |
|---|---|
| ERROR_SUCCESS |  The monitoring has been successfully stopped for the given driver. |
| ERROR_INVALID_HANDLE | The handle supplied in the parameter is not valid. |
| Other | An error has occurred. |


## Remarks




This routine does exactly the opposite of the [IRPMonDllDriverStartMonitoring](Function_IRPMonDllDriverStartMonitoring) function.





The routine removes all hooks placed on driver's DRIVER_OBJECT structure, so no events related
to the driver are detected any longer. Howerver, the driver is still remembered as being hooked;
its record remains in data structures of the IRPMon driver.To remove the "hooked" label from the
driver, use the [IRPMonDllUnhookDriver](Function_IRPMonDllUnhookDriver) function.




## See also

* [IRPMonDllDriverStartMonitoring](Function_IRPMonDllDriverStartMonitoring)
* [IRPMonDllHookDriver](Function_IRPMonDllHookDriver)
* [IRPMonDllUnhookDriver](Function_IRPMonDllUnhookDriver)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

