# OutputCSGUID Property

### Description

The **OutputCSGUID** is on optional property which sets or gets the
globally unique identifier (GUID) for defining the coordinate system for
the output recordset if it needs to be different than the
**CoordSystemsMgr**\'s coordinate system.

### Syntax

object.**OutputCSGUID**

### Elements

**object**

Required. The **CSSTransformPipe** object.

### DataType

Read-write Variant

### Remarks

This property is only needed if you want the coordinate system of the
**OutputRecordset** to be different than the **CoordSystemsMgr**'s
coordinate system. When using this property, the **CSSTransformPipe**
requires that a transformation has already been built to this coordinate
system. This can be done using the **ServerTransService** object. The
preferred way of defining the **OutputRecordset**'s coordinate system to
be different from the **CoordSystemsMgr**'s coordinate system is to use
the **OutputCSDefiningRecordset** and **OutputCSDefiningFieldName**
properties.
