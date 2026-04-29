# RecordCount Property

### Description

The **RecordCount** property specifies the record count of the
**LegendEntry** object that is represented by the **ThematicClass**
object.

### Syntax

object.**RecordCount**

### Elements

**object**

Required. The **ThematicClass** object.

### DataType

Read-Write long

### Remarks

This property is used by the thematic legend entry control to display
the record count of each of the classes. The count value is only valid
when pulled from one of the three methods (**GetLegendEntryClasses**,
**CreateRangeClasses**, or **CreateUniqueValueClasses**). If modified or
new **ThematicClass** objects are created, the value of this property is
incorrect.
