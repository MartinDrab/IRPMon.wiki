# _IRPMON_INIT_INFO structure

## Summary


Information required to initialize the IRPMon library.


## Members

### ConnectorType


Defines how to connect to the driver instance.


### <unnamed-tag>._IRPMON_DEVICE_INIT_INFO.DeviceName


Specifies name of the device object belonging to the
local IRPMon driver.


### <unnamed-tag>._IRPMON_NETWORK_INIT_INFO.Address


Domain or IP address where the remote IRPMon instance
is running.


### <unnamed-tag>._IRPMON_NETWORK_INIT_INFO.Service


Port number (in its string form) at which the instance listens.


### <unnamed-tag>._IRPMON_NETWORK_INIT_INFO.AddressFamily


Version of IP protocol used to establish the connection.



## Requirements

|   |   |
|---|---|
| **Header** | irpmondll-types.h |

