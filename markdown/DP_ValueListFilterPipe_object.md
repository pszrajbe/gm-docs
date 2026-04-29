# ValueListFilterPipe Object

### Description

This pipe takes as input one recordset, an array of **FieldNames**, and
an array of Values. Optionally, a **FilterMode** may be specified. The
input recordset is used as a building block for the output recordset.
All fields on the input recordset get carried to the output recordset.
The result is an output recordset that contains a subset of the original
input recordset records.

The pipe is very thin. All it does is to create the **CustomFilterPipe**
and **CustomFilterService** objects and to set the various properties on
them. All the logic for the comparisons is contained in the
**CustomFilterService**.

The **ValueListFilterPipe** can operate in *inclusion* or *exclusion*
mode. In inclusion mode, only those rows whose values appear in the
Values array are passed through to the output recordset; all other rows
are filtered out. In exclusion mode, only those rows whose values do not
appear in the Values array are passed through.

The **CustomFilterService** operates as follows:

- Constructs the comparison value of the current row from the
  recordset\'s fields as specified by the **FieldNames** property.
- If the **FilterMode** is inclusion, and the comparison value of the
  current row is found in the Values array, the row is passed through to
  the output recordset.
- If the **FilterMode** is exclusion, and the comparison value of the
  current row is not found in the Values array, the row is passed
  through to the output recordset.
- In all other cases, the current row is not passed through.

### Remarks
