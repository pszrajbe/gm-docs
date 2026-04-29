# GField Object

### Description

The **GField** object represents a column of data with a common data
type and a common set of properties. Methods for the **GField** object
allow the following controls:

- Return the number of bytes in the **GFields** collection of a
  **GRecordset** object.
- Append or return a value in a OLE Object or Memo field of a
  **GRecordset** object.

Properties for the **GField** object provide the following information
and controls:

- Return the name of the field and table definition that is the original
  data source for the field.
- Return the field\'s collating order and determine whether the data in
  the field can be modified.
- Set or get the field\'s name and characteristics (attributes).
- Specify if the field accepts zero-length string values and/or requires
  non-null values.
- Set or get the field data type, geometry type (if a geometry field),
  value, and default value.

The availability of some methods and properties are dependent on the
object owning the **GFields** collection object. For example, the
**SourceField** property is populated for **GField** objects whose
collection is owned by a **GRecordset** object, but is not populated for
**GField** objects whose collection is owned by a **GIndex** or
**GTableDef** object. Individual property and method topics describe if
a **GField\'s** method or property is restricted by the object\'s
hierarchy.

To create a new **GField** object in an **GIndex** or **GTableDef**
object, use the **CreateField** method. To define the fields, set the
**GField** object\'s properties. After creating and defining the field,
use the object.**GFields.Append** method to add the new **GField**
object to the collection.

------------------------------------------------------------------------

**Note:** The **GFields** collection object to which the new **GField**
object is appended depends on the object owning the **GFields**
collection. The parent object can be a **GIndex** or a **GTableDef**
object.

------------------------------------------------------------------------

### Remarks

The **Value** property is the default property for the **GField**
object. Therefore, the value of a **GField** object can be referenced
from its collection as follows:

**GFields**(\"GFieldname\")

The **GField** object can also be referenced from its collection by its
position in the collection as follows:

**GFields**(0)
