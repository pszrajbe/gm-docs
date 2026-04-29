# FieldProperty Object

### Description

The **FieldProperty** object provides or returns information stored as
metadata for a single **GField** object. In turn, the **GField** object
represents a single field in a database table.

Information is set and received by properties for the **FieldProperty**
object. These properties provide the following information and controls:

- Set or return the name of the **FieldProperty** object.
- Specify the referenced field as the key field or a non-key field.
- Specify whether a referenced geometry field is the primary geometry
  field or a non-primary geometry field.
- Set or return a description of the referenced field.
- Specify whether the referenced field is visible or hidden.
- Set or return the format in which to display the referenced field\'s
  data.
- Return the data type for the referenced field.
- Return the coordinate system index and geometry type for the
  referenced field (if referenced field is a geometry field).

### Remarks

The **FieldProperty** object exchanges information with the database
through a **MetaDataService** object. The **MetaDataService** object
specifies the database connection and table referenced within the
database and provides functions for exchanging data. The
**FieldProperty** object specifies and receives field metadata for the
referenced field. Therefore, a **MetaDataService** object must exist
before attempting to exchange information.

The referenced field must be a field that currently exists in the active
table. The active table is the table to which the **MetaDataService**
currently points. The
**MetaDataService.[TableName](SE_TableName_Property.htm)** property
specifies the name of the **GTabledef** object with which the
**TableProperty** object interacts.

The database reads and writes information transferred between a
**FieldProperty** object and the database to metadata tables. The
metadata table(s) used in the exchange depend on the data type of the
referenced field.
