# IRPMonDllDisconnect function

## Summary

Disconnects the current thread from the IRPMon Event Queue.


## Definition

```c
void cdecl IRPMonDllDisconnect(
   );
```

## Return Value


|  | Description 
||---|---|
| ERROR_SUCCESS | The thread successfully disconnected from the queue. |
| Other | An error occurred. |


