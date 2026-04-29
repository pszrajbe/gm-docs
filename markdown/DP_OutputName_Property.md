# OutputName Property

### Description

The **OutputName** property gets or sets the output name of the
corresponding field.

### Syntax

object.**OutputName**

### Elements

**object**

Required. The **FieldDefinition** object.

### DataType

Read-Write String

### Remarks

The default value for this property is the same as that of InputName.
The value must be unique within the collection of GFields that is
created for the output recordset. The uniqueness will be tested during
the creation of the GFields collection and during metadata population
when the output recordset is opened or reopened.
