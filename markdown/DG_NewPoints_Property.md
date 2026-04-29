# NewPoints Property

### Description

The **NewPoints** property is used for multiple edit types. For some
edit types, only a single point is specified, while for other edit
types, two points are specified. The **NewPoints** collection contains
objects of type Point. The collection is created by the Advisor, and its
contents are modified by the object that invoked the event handler.

### Syntax

object.**NewPoints**

### Elements

**object**

Required. The **CustomEditGeometryAdvisor** object.

### DataType

Read-Only **GMCollection**

### Remarks

There is no default value. The values in **NewPoints** must be specified
in the same coordinate system as the geometry in the recordset. See
[EditGeometryTypeConstants](DG_EditGeometryTypeConstants.htm) for
details.
