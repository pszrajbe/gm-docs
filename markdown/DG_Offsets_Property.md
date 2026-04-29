# Offsets Property

### Description

The **Offsets** property indicates the distance and direction to move
some or all of the vertices of the geometry that is specified by the
**Recordset** and **GeometryFieldName** properties. The **Offsets**
collection contains objects of type Vector. The collection is created by
the Advisor, and its contents are modified by the object that invoked
the event handler.

### Syntax

object.**Offsets**

### Elements

**object**

Required. The **CustomEditGeometryAdvisor** object.

### DataType

Read-Only **GMCollection**

### Remarks

There is no default value. See
[EditGeometryTypeConstants](DG_EditGeometryTypeConstants.htm) for
details.
