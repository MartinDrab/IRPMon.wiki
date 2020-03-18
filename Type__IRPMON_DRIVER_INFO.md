# _IRPMON_DRIVER_INFO structure

## Summary


Stores information about one driver existing in the system. 


## Members

### DriverObject


Address of the driver (its DRIVER_OBJECT structure). 


### DriverName


Driver name, will never be NULL. 


### DeviceCount


Number of device objects owned by the driver. 


### Devices


Pointer to an array of pointers to @link(IRPMON_DEVICE_INFO) each
	    containing information about one device owned by the driver. Number
		of entries is reflected by the DeviceCount member. 



## Requirements

|   |   |
|---|---|
| **Header** | irpmondll-types.h |

