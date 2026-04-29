# InputObjects Property

### Description

The **InputObjects** property is an object that allows custom event
handler objects to define objects to which to snap and thus to produce
snap information via the **SnapResult** property.

### Syntax

object.**InputObjects**

### Elements

**object**

Required. The **CustomSnapAdvisor** object.

### DataType

Read-only Object

### Remarks

The types of objects that can be assigned to this property are a
Geometry object, **LocatedObjectsCollection**, **GeometryObject**, and
**GMCollection**. If other objects are assigned to this property, the
Snap Operation expects the calling object or the custom event handler to
process the object.
