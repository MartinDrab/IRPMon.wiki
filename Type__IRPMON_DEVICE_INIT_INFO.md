# _IRPMON_DEVICE_INIT_INFO struct

## Summary


Defines parameter necessary for connecting to IRPMon driver's control device.


## Definition

```c
typedef struct _IRPMON_DEVICE_INIT_INFO {
    wchar_t* DeviceName;
} IRPMON_DEVICE_INIT_INFO, *PIRPMON_DEVICE_INIT_INFO;
```

## Members

### DeviceName


Specifies name of the device object belonging to the
local IRPMon driver.



## Requirements

|   |   |
|---|---|
| **Header** | irpmondll-types.h |

