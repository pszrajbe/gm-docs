# AfterWriteResult Event

### Description

The **AfterWriteResult** event is raised to indicate that the editing of
the feature\'s geometry has been written to the warehouse.

### Syntax

object\_**AfterWriteResult(*Canceled, NewGeometry, PropertiesOverridden,
AnchorPoint, Angle, AppendSegment, Height, NewPoints, Offsets*)**

### Elements

**object**

Required. The **CustomEditGeometryAdvisor** object.

**Canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not the edit was canceled. The
default value is False.

**NewGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The geometry after it was edited.

**PropertiesOverridden**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether the custom advisor\'s properties
were overridden by an event handler. If *PropertiesOverridden* is TRUE,
the following parameters will contain new values depending on the edit
type: *AnchorPoint*, *Angle*, *Height*, *NewPoints*, and *Offsets*.

**AnchorPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***: See the *PropertiesOverridden* parameter.

**Angle**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***: See the *PropertiesOverridden* parameter.

**AppendSegment**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: This argument is not currently used.

**Height**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***: See the *PropertiesOverridden* parameter.

**NewPoints**

***I/O***: Input ***R/O***: Required ***DataType***: GMCollection\
***Description***: See the *PropertiesOverridden* parameter.

**Offsets**

***I/O***: Input ***R/O***: Required ***DataType***: GMCollection\
***Description***: See the *PropertiesOverridden* parameter.

### Remarks
