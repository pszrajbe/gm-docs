# ReferenceSpace Property

### Description

The **ReferenceSpace** property sets or gets the active reference space
used for performing measurements. The reference space is designated by a
constant value. This property specifies whether measurements are
calculated on the projection plane defined by the given coordinate
system or on the ellipsoid it references.

### Syntax

object.**ReferenceSpace**

### Elements

**object**

Required. The **MeasurementService** object.

### DataType

Read-write
[**CSSReferenceSpaceConstants**](ms-its:GRHCSS.chm::/CS_untitled00000098.htm)
enum

### Remarks

The default value for the **ReferenceSpace** property is
*gmcssGeographic*. Setting the **ReferenceSpace** property to the value
*gmcssGeographic* when the **CoordSystem** property is set to a
projection type coordinate system having an undefined projection
algorithm will produce an error (such a system is unable to reference
the ellipsoid).
