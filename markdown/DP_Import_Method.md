# Import Method

### Description

The **Import** method bulk loads the recordset with in-memory data.

### Syntax

object.**Import(*vInput, vRows*)**

### Elements

**object**

Required. The **CustomDataPipe** object.

**vInput**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***:

**vRows**

***I/O***:Input ***R/O***: Optional ***DataType***: Variant\
***Description:***

### Return Value

***DataType***:\
***Description:***

### Remarks

This method imports the data and optionally the schema from the input
arguments. It may take two forms of input in the vInput argument: a
GRecordset or an array of values.

**GRecordset**

If the input is a GRecordset and the schema has not yet been defined,
the method will clone the schema of the given recordset and then import
the data.

If the input is a GRecordset and the schema has been defined, only the
data will be imported. In this case the import is provided into
corresponding fields determined by field name pairs:

- If an input recordset field does not exist in the pipe schema, it is
  ignored.
- If a field in the pipe schema does not exist in the input recordset,
  GField.DefaultValue from the field in the pipe schema determines the
  imported value. If the schema definition for this field is required
  and GField.DefaultValue is not set, the import will fail.
- If there is a pairing by name, but the data types, subtypes, sizes,
  and/or coordinate systems of the fields do not match, an exception is
  thrown.

**Array of values**

The input can be a two-dimensional safe array. The first array subscript
identifies the field, and the second identifies the row number. To input
a safe array of values, the schema must already be defined.

The parameter vRows, if used for either the GRecordset or array of
values case, then represents the number of rows to be imported.

For import from GRecordset, the import will import the requested number
of rows beginning with the current position in the GRecordset. For
import from an array of values, the import will import the requested
number of rows beginning with the first row.

If the requested number of rows is higher than the available number of
rows, only the available rows are imported. If the vRows argument is
missing, the whole recordset or array is imported. Correct values for
the vRows parameter are missing, empty, null, and a value that is
convertible to LONG.

**Note**: If passing **GRecordset** and number of rows (Variant), the
recordset position is advanced past the last imported position. For
example:

objCDP.**Import** objRS, 1

will implicitly call objRS.**MoveNext**
