# DeltaFlattening Property

### Description

The **DeltaFlattening** property defines the difference between the
flattening of the forward output reference ellipsoid and the flattening
of the forward input reference ellipsoid for the **StandardMolodensky**
object. This property is unitless.

### Syntax

object.**DeltaFlattening**

### Elements

**object**

Required. The **StandardMolodensky** object.

### DataType

Read-write Double

### Remarks

The **DeltaFlattening** property will be set automatically when the
datum transformation\'s forward input and output space geodetic datums
are both set, provided those datums are not explicitly undefined or
user-defined. Because named horizontal datums have this ability to
automatically set Standard Molodensky ellipsoid information, named
datums are preferable to the user-defined datum setting.
