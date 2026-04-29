# SortKey Object

### Description

The **SortKey** object specifies an input recordset field and sort order
(ascending or descending) by which the output recordset is sorted.
Create a **SortKey** object for each field on which to sort.

### Remarks

SortKey objects are created outside of the **SortPipe** and **SortKeys**
objects. The **SortKey** object does not become part of the sort
criteria until it is appended to the **SortKeys** collection. The order
in which **SortKey** objects are appended determines the sort priority.
