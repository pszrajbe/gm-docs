**Attributes Constants**

Constant Value Meaning

*gdbDescending* 1 The field is sorted in descending (Z-A or 100-0)
order. This value applies only to a **GField** object in a **GFields**
collection of a **GIndex** object). If this constant is omitted, the
field is sorted in ascending (A-Z or 0-100) order (default).

***gdbFixedField*** 1 The field size is fixed (default for Numeric
fields). ****

gdbVariableField 2 The field size is variable (Text fields only). ****

gdbAutoIncrField 16 The field value for new records is automatically
incremented to a unique Long integer that cannot be changed. This is
only valid if the Type is *gdbLong*.

***gdbUpdatableField*** 32 Updatable ****
