# MeasurementReferenceSpace Property

### Description

The **MeasurementReferenceSpace** property is used to specify the
reference space in which the geometries are measured.

### Syntax

object.**MeasurementReferenceSpace**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write
[**CSSReferenceSpaceConstants**](ms-its:GRHCSS.chm::/CS_untitled00000098.htm)
enum

### Remarks

This property specifies whether measurements are calculated on the
projection plane defined by the given coordinate system, or on the
ellipsoid it references. The following constants may be used for this
property:\>/p\>

1.  gmcssGeographic = 0
2.  gmcssProjection = 1 (default)

This property is optional.
