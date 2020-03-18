# _IRPMON_DEVICE_INFO structure

## Summary


Stores information about one device object existing in the system. 


## Members

### DeviceObject


Object address (address of its DEVICE_OBJECT structure). 


### AttachedDevice


Address of device object attached to this one. NULL value means no device
	    is attached. 


### Name


Name of the device. If the device has no name, this field points to a null
	    character. Will never be NULL. 



## Requirements

|   |   |
|---|---|
| **Header** | irpmondll-types.h |

