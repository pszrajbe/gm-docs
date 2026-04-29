# TableProperty Object

### Description

The **TableProperty** object provides or returns information stored as
metadata for a single **GTabledef** object. Information is set and
received by properties for the **TableProperty** object. These
properties provide the following information and controls:

- Set or return a description of the feature related to the active
  database table
- Set or return the name of the **TableProperty** object.
- Return the geometry type and name of the primary geometry field for
  the feature related to the active database table.
- Set or return the primary spatial-geometry field for the feature
  related to the active database table.

### Remarks

The **TableProperty** object exchanges information with a database
through a **MetaDataService** object. The **MetaDataService** object
specifies the database connection and table referenced within the
database and provides functions for exchanging data. The
**TableProperty** object specifies and receives table metadata for the
referenced database table. Therefore, a **MetaDataService** object must
exist before attempting to exchange information.

The database reads and writes information transferred between a
**TableProperty** object and the database, to a metadata table (commonly
referred to as table metadata). The row referenced in the table metadata
depends on the table to which the **MetaDataService** currently points.
The **MetaDataService.[TableName](SE_TableName_Property.htm)** property
specifies the name of the **GTabledef** object with which the
**TableProperty** object interacts. The
**MetaDataService.[MetadataTableName](SE_MetadataTableName_Property.htm)**
property returns the name of the metadata table with which the
**TableProperty** object currently interacts.
