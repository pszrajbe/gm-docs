# OutputCSDefiningRecordset Property

### Description

The **OutputCSDefiningRecordset** is an optional property which sets or
gets a **GRecordset** object containing a geometry field whose
coordinate system defines the coordinate system for the
**OutputRecordset** if it needs to different than the
**CoordSystemsMgr**\'s coordinate system.

### Syntax

object.**OutputCSDefiningRecordset**

### Elements

**object**

Required. The **CSSTransformPipe** object.

### DataType

Read-write **GRecordset** object

### Remarks

This property is only needed if you want the coordinate system of the
**OutputRecordset** to be different than the **CoordSystemsMgr**'s
coordinate system. When using this property you must also specify the
**OutputCSDefiningFieldName** property.
