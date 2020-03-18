# _HOOKED_DRIVER_INFO structure

## Summary


Contains information about one driver hooked by the IRPMon driver. 


## Members

### EntrySize


Size of this structure. 


### ObjectId


ID of the object, used within the IRPMon driver. 


### DriverObject


Address of driver's DRIVER_OBJECT structure. 


### MonitoringEnabled


Indicates whether the IRPMon driver monitors events related to the target
	    driver. If set to TRUE, the information about the events is stored in the
		IRPMon Event Queue. 


### NumberOfHookedDevices


Number of devices, monitored by the IRPMon driver (not including the new ones).
	 *  Each is described by a single @link(HOOKED_DEVICE_INFO) structure. The first
	 *  structure is placed just after his record.



### DriverNameLen


Length of the driver name, in bytes. The terminating null character is
	    included in the value. 


### DriverName


The first character of the name. 



## Requirements

|   |   |
|---|---|
| **Header** | kernel-shared.h |

