# LiteralConversion Interface

### Description

The **LiteralConversion** interface is implemented by the
**LiteralConversion** extensions: **DefaultValueLiteralConversion** and
**SQLLiteralConversion**.

GDO servers generally support the native SQL dialect of the underlying
data store in order to provide complete access to the available
functionality. But it can be difficult for the client code to know how
to format string literals that are used to represent various data values
in SQL query statements and to set default values. The
**LiteralConversion** Extensions -- **DefaultValueLiteralConversion**
and **SQLLiteralConversion** -- help to solve this problem by providing
a means to translate between data values of well-known types / formats
and the equivalent string constants.

Both of these extensions implement the same interface:
**LiteralConversion**. In each of them, the **ConvertToLiteral** method
converts from data values to literal strings, and the
**ConvertFromLiteral** method converts from literal strings to data
values.

These extensions are optional. Servers are not obligated to implement
them and, if they do, they are not obligated to implement them on fields
of every type. And they should never be implemented on fields of a type
that cannot take on a default value or which cannot be used as filter
criteria in an SQL WHERE clause, such as *gdbLongBinary*, *gdbGraphic*,
or *gdbSpatial*.

These extensions are most needed for fields of the following data types
because the syntax for literal constants that represent their values is
the most variable: *gdbSingle*, *gdbDouble*, *gdbText*, *gdbMemo*,
*gdbDate*, or *gdbBoolean*.

If implemented, the **LiteralConversion** extensions reside on selected
**GField** objects of the **GTableDef.GFields** and
**GRecordset.GFields** collections.
