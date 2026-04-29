# BeforeWriteResult Event

### Description

The **BeforeWriteResult** event is raised to indicate that the process
of editing a feature\'s geometry has been performed, but the result has
not been written to the warehouse.

### Syntax

object\_**BeforeWriteResult(*OriginalGeometry, NewGeometry,
PropertiesOverridden, AnchorPoint, Angle, AppendSegment, Height,
NewPoints, Offsets, Cancel*)**

### Elements

**object**

Required. The **CustomEditGeometryAdvisor** object.

**OriginalGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The geometry before it was edited.

**NewGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The geometry after it was edited.

**PropertiesOverridden**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether the advisor\'s properties were
overridden by an event handler. If *PropertiesOverridden* is TRUE, the
following parameters will contain new values depending on the edit type:
*AnchorPoint*, *Angle*, *Height*, *NewPoints*, *AnchorPoint*, and
*Offsets*.

**AnchorPoint**

***I/O***: Output ***R/O***: Required ***DataType***: Point\
***Description***: See the *PropertiesOverridden* parameter.

**Angle**

***I/O***: Output ***R/O***: Required ***DataType***: Double\
***Description***: See the *PropertiesOverridden* parameter.

**AppendSegment**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: This argument is not currently used.

**Height**

***I/O***: Output ***R/O***: Required ***DataType***: Double\
***Description***: See the *PropertiesOverridden* parameter.

**NewPoints**

***I/O***: Output ***R/O***: Required ***DataType***: GMCollection\
***Description***: See the *PropertiesOverridden* parameter.

**Offsets**

***I/O***: Output ***R/O***: Required ***DataType***: GMCollection\
***Description***: See the *PropertiesOverridden* parameter.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: This parameter is set by an event handler to indicate
whether or not to cancel the edit result. The default value is False.

### Remarks
