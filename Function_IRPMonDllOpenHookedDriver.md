# IRPMonDllOpenHookedDriver function

## Summary

Open a handle to a given driver monitored by the IRPMon driver.


## Definition

```c
void cdecl IRPMonDllOpenHookedDriver(
    const long System.Void* ObjectId,
    const long System.Void** Handle
   );
```

## Parameters

### ObjectId


ID of the target driver. IDs can be obtained from the
'ObjectId' member of the [HOOKED_DRIVER_UMINFO](Type__HOOKED_DRIVER_UMINFO) structure retrieved
by the [IRPMonDllDriverHooksEnumerate](Function_IRPMonDllDriverHooksEnumerate) function.


### Handle


Address of variable that receives the newly opened handle. The
handle can be then used to control the hooked driver.


## Return Value


| Value | Description |
|---|---|
| ERROR_SUCCESS | The handle has been successfully created. |
| Other | An error occurred |


## Remarks


When no longer needed, the handle should be closed via the [IRPMonDllCloseHookedDriverHandle](Function_IRPMonDllCloseHookedDriverHandle)
function. Alternatively, the [IRPMonDllUnhookDriver](Function_IRPMonDllUnhookDriver) routine may also be used to close the
handle, however, it also unhooks the driver represented by the handle.


## See also

* [HOOKED_DRIVER_UMINFO](Type__HOOKED_DRIVER_UMINFO)
* [IRPMonDllCloseHookedDriverHandle](Function_IRPMonDllCloseHookedDriverHandle)
* [IRPMonDllDriverHooksEnumerate](Function_IRPMonDllDriverHooksEnumerate)
* [IRPMonDllUnhookDriver](Function_IRPMonDllUnhookDriver)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

