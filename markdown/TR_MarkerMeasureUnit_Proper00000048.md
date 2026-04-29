# MarkerMeasureUnit Property

### Description

The **MarkerMeasureUnit** property gets or sets the linear unit measure
for the data in the **MarkerMeasureFieldName** field. The possible
values come from the **GetUnitName** method of the **UnitsofMeasure
object**.

### Syntax

object.**MarkerMeasureUnit**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

If the **EventReferenceType** is *gmnMarkerOffsetEvents* and the
**MarkerType** is *gmnExternalMeasureMarkers*, the **MarkerMeasureUnit**
property is required before the **OutputRecordset** can be referenced.
