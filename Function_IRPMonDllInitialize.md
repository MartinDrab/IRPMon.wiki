# IRPMonDllInitialize function

## Summary


Initializes the IRPMon library and connects the current process to the
IRPMon driver.


## Definition

```c
void cdecl IRPMonDllInitialize(
    const _IRPMON_INIT_INFO *Info
   );
```

## Parameters

### Info


Determines how to connect to an IRPMon driver instance. The library
can connect etiher to a locally installed IRPMon driver, or to an
IRPMon server instance running on remote machine.


## Return Value


| Value | Description |
|---|---|
| ERROR_SUCCESS | The initialization was successful. |
| Other | An error occurred. |


## Remarks


This routine must be successfully called before any other routine exported
by the library.


## See also

* [_IRPMON_INIT_INFO](Type__IRPMON_INIT_INFO)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

