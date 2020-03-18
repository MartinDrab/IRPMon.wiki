# IRPMonDllInitialized function

## Summary

Checks whether the IRPMon library is initialized.


## Definition

```c
void cdecl IRPMonDllInitialized(
   );
```

## Return Value


Returns a boolean value indicating whether the library is initialized.


## Remarks


The library is considered initialized if and only if a connection to the IRPMon
driver device object is established (locally or remotely).



## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

