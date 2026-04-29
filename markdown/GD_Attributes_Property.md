# Attributes Property

### Description

The **Attributes** property indicates one or more characteristics of a
**GField** object. These characteristics specify if the field is a fixed
or variable field, automatically increments, and so forth. Applicable
characteristics depend on the field type.

Select the **Constant** button for a list of possible constant values.

### Syntax

object.**Attributes**

### Elements

**object**

Required. The **GField** object.

### DataType

The read/write characteristics depend on the object owning the
**GField** object as follows:

**GIndex** Read-write Long until the **TableDef** object that the
**Index** object is appended to is appended to a **GDatabase** object;
then the property is read-only

**GRecordset** Read-only Long

**GTableDef** Read-write Long before the **GField** object is appended
to the **GTableDef.GFields** collection; Read-only Long after the
**GField** object is appended

### Remarks

The **Attributes** property of each **GField** object belonging to the
**GIndex** object determines the order of records returned.
