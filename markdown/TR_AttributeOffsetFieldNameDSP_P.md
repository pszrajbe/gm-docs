# AttributeOffsetFieldName Property

### Description

The **AttributeOffsetFieldName** property gets or sets the name of a
field in the EventRecordset that contains values to generate output
geometry at scaled offset.

### Syntax

object.**AttributeOffsetFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The **AttributeOffsetFieldName** is optional. The default value is NULL.
The **OffsetUnit** property is used to determine the unit of the values
stored in the specified field. If this property is set, the actual
display offset will be \<NumericOffset\> + the value of
\<AttributeOffsetFieldName \* AttributeOffsetScale\>.
