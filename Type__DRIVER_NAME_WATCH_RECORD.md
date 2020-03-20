# _DRIVER_NAME_WATCH_RECORD struct

## Summary


Contains information about one watched driver name.


## Definition

```c
typedef struct _DRIVER_NAME_WATCH_RECORD {
    DRIVER_MONITOR_SETTINGS MonitorSettings;
    PWCHAR DriverName;
} DRIVER_NAME_WATCH_RECORD, *PDRIVER_NAME_WATCH_RECORD;
```

## Members

### MonitorSettings


Monitoring settings to apply when the driver with the specified
name is detected.


### DriverName


Name of the driver object, in absolute format (Object Manager namespace).


## See also

* [_DRIVER_MONITOR_SETTINGS](Type__DRIVER_MONITOR_SETTINGS)


## Requirements

|   |   |
|---|---|
| **Header** | irpmondll-types.h |

