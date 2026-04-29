# AttributeFieldNames Property

### Description

The **AttributeFieldNames** property sets or gets the field that is used
to create the sub legend entries. This field must exist in the
**InputRecordset** of the **LegendEntry**.

### Syntax

object.**AttributeFieldNames**

### Elements

**object**

Required. The **ThematicClassificationService** object.

### DataType

Read-Write VARIANT

### Remarks

This property is required and has no default value. The property can be
a Variant of type BSTR, or a Variant that contains an array of BSTRs.
The supported field types are Text (only for UniqueValueClasses), Memo
(only for UniqueValueClasses), Byte, Short, Long, Currency, Single, and
Double.

**Note:** For this version, only the first attribute is considered.
