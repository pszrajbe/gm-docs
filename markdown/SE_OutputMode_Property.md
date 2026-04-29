# OutputMode Property

### Description

The **OutputMode** property specifies the mode of output operation.
Predefined constants are available to specify the **OutputMode**. The
default value for this property is *gmopmNewOrAppend*.

### Syntax

object.**OutputMode**

### Elements

**object**

Required. The **OutputToTableService** object.

### DataType

Read/write enum type

### Remarks

This is an optional property, and the default value for this property is
*gmopmNewOrAppend*. While outputting data, a metadata match is ensured.
The metadata match is successful if:

- The source fields match the required fields in the target. Extra
  fields may exist in the source or target.
- The geometry field matching is done based on its type and sub-type but
  not based on its name.
- The field matching is done based on their sub types, if the source
  **GRecordset** has more than one geometry field,.
- The matching is done on sequence, if the source **GRecordset** has
  multiple geometry fields and their type and subtypes are the same. For
  example: if SrcFld1, Srcfld2 in source and TrgtFld1, TrgtFld2 in
  target, the mapped pairs will be SrcFld1/TrgtFld1, SrcFld2/TrgtFld2.
- The CSGUID of the geometry fields need not match if the CS is
  available to this service.

The metadata match fails if:

- The source does not have fields matching the required fields in the
  target, and those required fields do not have default values or are
  not autonumbers.
- Non-geometry (attribute) fields do not match in name and type.
- The target field is read-only.
- The CSGUID of geometry fields have to match if the source CoordSystem
  extension is not available to this service.

The supported output modes are the following:

  ----------------------------- ---
  *gmopmCreateNewTable*         1
  *gmopmAppendToTable*          2
  *gmopmNewOrAppend*            3
  *gmopmUpdateTable*            4
  *gmopmAppendAndUpdateTable*   5
  *gmopmForceAppendToTable*     6
  ----------------------------- ---

Data servers decorate table names in different ways, and it is necessary
to know the decorated name and to verify its existence. The following
mechanism determines the actual name served by a data server and
verifies its existence:

1.  Call GDatabase.CreateTabledef to create a new GTableDef object.
2.  Set GTableDef.Name to the name given as input to the service.
3.  Get GTableDef.Name to obtain the actual name that will be used by
    the server.
4.  Release the new GTableDef so that the object will be destroyed.
5.  Call GTableDefs.Item() to determine whether the table already exists

- *gmopmCreateNewTable*:
  - A new table is created and populated. If the table already exists in
    the database, the error \"OutputToTableService cannot create table
    with the \<OutputTableName\> name, since a table with this name
    already exists.\" is raised.
  - All displayable fields and spatial fields are created and populated
    in the new table. All the nondisplayable fields are ignored.
    - If the input **GRecordset\'s** fields do not honor the EPS, all
      the input fields are treated as displayable.
    - If the input **GRecordset's** geometry fields do not support the
      CoordSystem extension to get the coordinate system object, and if
      the CSGUID associated with the input geometry fields do not exist
      in the target warehouse, the output process is terminated with an
      error message.
  - Preserving the primary key in the output table depends on the
    **NewTableKeyMode** property.
- *gmopmAppendToTable*: The input **GRecordset** is appended to the
  output table.
  - If the table does not exist in the target, the error \"The specified
    output table \'\<OutputTableName\>\' does not exist in the target
    connection.\" is raised.
  - If the specified \'\<OutputTableName\>\' table exists but the
    metadata does not match for the Append operation, an error is raised
    as follows:
    - If a target primary key field is not an autonumber, and a matching
      field does not exist in the input **GRecordset**, the error
      \"Append operation cannot be done because the input GRecordset
      does not have a matching primary key field \'\<FieldName\>\' of
      \<OutputTableName\> table.\" is raised.
    - If the target field does not have a default value and is a
      required field, and if the matching field does not exist in the
      input **GRecordset**, the error \"Append operation cannot be done
      because the input GRecordset does not have a matching required
      field \'\<FieldName\>\' of \<OutputTableName\> table.\" is raised.
  - If the primary key of the target table is an autonumber, and the
    metadata is matched between the source and the target, the Append
    operation does not copy the source records if they already exist in
    the target table.
- *gmopmNewOrAppend*: If the output table does not exist, a new table is
  created and populated as stated in *gmopmCreateNewTable* mode. If the
  table exists and the metadata matches, the input **GRrecordset** is
  appended to the output table as stated in *gmopmAppendToTable* mode.
- *gmopmUpdate*: Updates the matching record in the output table.
  - If the table does not exist, an error is returned.
- *gmopmUpdateAndAppend*: Updates the matching records and appends the
  remaining unmatched records from the input **GRecordset**.
  - If the table does not exist, an error is raised.
- *gmopmForceAppendToTable*: Same as *gmopmAppendToTable* mode, except
  when the target primary key is an auto number. In this case, this
  output mode ignores that auto number field when performing metadata
  matching, and appends the record with a new autonumber key value.
  - If the primary key of the target table is an auto number, the 'Force
    Append' operation may create duplicate records in the target table.
