# MetaDataService Object

### Description

The **MetaDataService** object controls information stored in the
database metatables. Properties and methods for this object add, delete,
modify, and return information from these metadata tables. Metadata is
read from and written to **TableProperty** and **FieldProperty**
objects; the information exchange is executed through the
**MetaDataService** object.

Methods for the **MetaDataService** object provide the following
controls for database metadata:

- Return a list of all tables in the connected database and all fields
  for a specified table.
- Verify that all features in the database metadata appear in the
  application metadata .
- Add, delete, retrieve, and modify data between the database table
  metadata and **TableProperty** objects.
- Add, delete, retrieve, and modify data between the database field
  metadata and **FieldProperty** objects.

Properties for the **MetaDataService** object provide the following
controls for database metadata:

- Specify the database for which to connect and the table within that
  database for which to process metadata.
- Return the name of the metadata table containing the table metadata.
- Return the names of the metadata tables containing the field metadata.
  These tables include the attribute properties, geometry properties,
  and field look-up information.

### Remarks
