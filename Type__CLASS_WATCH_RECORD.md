# _CLASS_WATCH_RECORD struct

## Summary


Contains information about one device setup class watched by the
IRPMon driver.


## Definition

```c
typedef struct _CLASS_WATCH_RECORD {
    GUID ClassGuid;
    PWCHAR ClassGuidString;
    BOOLEAN UpperFilter;
    BOOLEAN Beginning;
} CLASS_WATCH_RECORD, *PCLASS_WATCH_RECORD;
```

## Members

### ClassGuid


CLass GUID, in its binary form.


### ClassGuidString


Class GUID, in its string form.


### UpperFilter


Indicates whether the driver installed itself as an upper filter
(`TRUE`) or lower filter (`FALSE`) for the class.


### Beginning


Determines whether the driver is installed as the first (`TRUE`)
or last (`FALSE`) filter driver in the filter list.



## Requirements

|   |   |
|---|---|
| **Header** | irpmondll-types.h |

