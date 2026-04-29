# OutputCSDefiningFieldName Property

### Description

The **OutputCSDefiningFieldName** is an optional property which sets or
gets the name of the geometry field within a **GRecordset** object whose
coordinate system defines the coordinate system for the
**OutputRecordset** if it needs to different than the
**CoordSystemsMgr**\'s coordinate system.

### Syntax

object.**OutputCSDefiningFieldName**

### Elements

**object**

Required. The **CSSTransformPipe** object.

### DataType

Read-write String

### Remarks

This property is only needed if you want the coordinate system of the
**OutputRecordset** to be different than the **CoordSystemsMgr**'s
coordinate system. When using this property you must also specify the
**OutputCSDefiningRecordset** property.
