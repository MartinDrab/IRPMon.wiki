# _HOOKED_DEVICE_UMINFO structure

## Summary


Contains information about one device monitored by the IRPMon driver.


## Members

### ObjectId


ID of the object, used within the IRPMon driver.


### DeviceObject


Address of device's DEVICE_OBJECT structure.


### DeviceName


Name of the hooked device. Can never be NULL.


### DeviceNameLen


Length of the device name, in bytes. The value does not include the
terminating null character.


### FastIoSettings


Indicates which types of fast I/O requests are monitored. THe exact
meaning of each entry is still undefined.


### IRPSettings


Indicates which types of IRP requests are monitored. THe exact
  meaning of each entry is still undefined. 
  NOTE: 0x1b = IRP_MJ_MAXIMUM_FUNCTION.


### MonitoringEnabled


Indicates whether the monitoring is active for the device.



## Requirements

|   |   |
|---|---|
| **Header** | general-types.h |

