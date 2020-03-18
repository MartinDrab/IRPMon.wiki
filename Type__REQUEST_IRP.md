# _REQUEST_IRP structure

## Summary

Sets results of a given request, both its value and type. The result is written to the header. 


## Members

### Header


The header. 


### MajorFunction


The major function (IRP_MJ_XXX constants). 


### MinorFunction


The minor function (related to the major function), IRP_MN_XXX constants. 


### PreviousMode


Value of the ExGetPreviousMode at the time of the request retrieval. 


### RequestorMode


Indicates whether the creator of the request is sent by user application
	    or by a kernel component. 


### IRPAddress


Address of the IRP structure representing the request. 


### IrpFlags


Irp->Flags 


### FileObject


Irp->FileObject


### Arg1


The first argument of the request. 


### Arg2


The second argument of the request. 


### Arg3


The third argument of the request. 


### Arg4


The fourth argument of the request. 


### IOSBStatus


Value of the Irp->IoStatus.Status at time of IRP detection. 


### IOSBInformation


Value of the Irp->IoStatus.Information at time of IRP detection. 


### RequestorProcessId


PID of the process originally requesting the operation. 


### DataSize


Number of data bytes associated with the request. 



## Requirements

|   |   |
|---|---|
| **Header** | general-types.h |

