# SortPipe Object

### Description

The **SortPipe** object contains provides automation for creating a
sorted recordset. This object requires an input recordset and a
collection of sort criteria to create the sorted recordset.

Assigning a **SortKeys** collection object to the **SortPipe.SortKeys**
object property specifies the sort criteria. In turn, a sequence of
**SortKey** objects comprise the **SortKeys** collection object. Each
**SortKey** object specifies a field on which to sort and sort order
(ascending or descending). The **SortKey** object sequence within the
**SortKeys** collection object determines the sort priority.

### Remarks

Specify the input recordset and sort criteria collection before
referencing the output recordset. Otherwise, an error results.
