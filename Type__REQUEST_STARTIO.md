# _REQUEST_STARTIO structure

## Summary


Represents an event reporting an invocation of driver's StartIo routine. 


## Members

### Header


Request header. 


### IRPAddress


Address of an IRP structure passed to the routine. 


### MajorFunction


Major type of the IRP (IRP_MJ_XXX constant). 


### MinorFunction


Minor type of the IRP (IRP_MN_XXX constant). 


### Arg1


The first argument of the operation. 


### Arg2


The second argument of the operation. 


### Arg3


The third argument of the operation. 


### Arg4


The fourth argument of the operation. 


### Information


Value of the Irp->IoStatus.Information after calling the original
	    dispatch routine. 


### Status


Value of the Irp->IoStatus.Status after calling the original
	    dispatch routine. 


### DataSize


Length of data associated with the request. 



## Requirements

|   |   |
|---|---|
| **Header** | general-types.h |

