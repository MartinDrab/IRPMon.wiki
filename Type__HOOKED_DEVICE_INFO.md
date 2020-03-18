# _HOOKED_DEVICE_INFO structure

## Summary


Name of the communication device visible for user mode applications. 
Contains information about one device monitored by the IRPMon driver. 


## Members

### EntrySize


Size of this record, in bytes 


### ObjectId


ID of the object, used within the IRPMon driver. 


### DeviceObject


Address of device's DEVICE_OBJECT structure. 


### FastIoSettings


Indicates which types of fast I/O requests are monitored. THe exact
	   meaning of each entry is still undefined. 


### IRPSettings


Indicates which types of IRP requests are monitored. THe exact
	   meaning of each entry is still undefined. 
	   NOTE: 0x1b = IRP_MJ_MAXIMUM_FUNCTION. 


### MonitoringEnabled


Indicates whether the monitoring is active for the device. 


### DeviceNameLen


Length of the device name, in bytes. The terminating null character is
	    included in the value. 


### DeviceName


The first character of the name. 



## Requirements

|   |   |
|---|---|
| **Header** | kernel-shared.h |

