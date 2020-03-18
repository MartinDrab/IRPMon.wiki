# IRPMonDllQueueClear function

## Summary

Discards all requests stored in the IRPMon Event Queue.


## Definition

```c
void cdecl IRPMonDllQueueClear(
   );
```

## Return Value


| Value | Description |
|---|---|
| ERROR_SUCCESS | The queue has been successfully cleared. |
| Other | An error occurred. |



## Requirements

|   |   |
|---|---|
| **Header** | irpmondll.h |
| **Library** | irpmondll.lib |
| **DLL** | irpmondll.dll |

