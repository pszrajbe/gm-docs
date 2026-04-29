# LRSMeasureUnit Property

### Description

The **LRSMeasureUnit** property gets or sets the linear unit of measure
for the data in the **LRSBeginMeasureFieldName** and
**LRSEndMeasureFieldName** fields. The possible values come from the
**UnitsOfMeasure** object.

### Syntax

object.**LRSMeasureUnit**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write String

### Remarks

This property is required before the
**LocationByPoint/LocationByMeasure/LocationByMarketOffset** methods can
be called. Even when the **LRSType** is *gmnLRSDuration*, this unit is
used for both measure fields in the **LRSRecordset**.
