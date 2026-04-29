# AutoIncrSequence Interface

### Description

Some data servers allow client software to explicitly set the value of
*AutoIncr* fields. However, this can potentially cause the internal
sequencing algorithm of the data server to generate non-unique values
that would generate constraint violations if the AutoIncr field is a key
field. The **AutoIncrSequence** extension provides a way for client
software to notify the data server to refresh its internal *AutoIncr*
field sequencing after a series of direct edits to *AutoIncr* fields.

The **AutoIncrSequence** interface is returned from the call to
GField::GetExtension. After client software makes a series of explicit
value assignments to an *AutoIncr* field, it calls the
**RefreshAutoIncrSequence** method on this interface to tell the data
server to refresh its internal sequencing for the corresponding field.
The data server automatically determines the next value internally. The
Oracle Object Model data server automatically determines the next value
by calculating the maximum value for the field, and then dropping and
recreating the underlying sequence with a start value of
max_field_value + 1.

### Remarks
