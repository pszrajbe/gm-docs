# EqualityExtension Object

### Description

The **EqualityExtension** object is a recordset extension object.
Methods for the **EqualityExtension** object determine if different
recordsets contain the same record. This determination is done by
returning a comparison key from the current record of one recordset and
passing it to another recordset. If the record exists in the second
recordset, an identical comparison key is found. The comparison key can
then be used to return the bookmark for the identical record.

There are two methods for the **EqualityExtension** object. These
methods provide the following controls:

- Return the comparison key for the current record
- Return the bookmark for the record with the specified comparison key

### Remarks

If the comparison key returned from one recordset is not found in the
second recordset, an error results.
