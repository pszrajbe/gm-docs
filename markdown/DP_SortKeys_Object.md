# SortKeys Object

### Description

The **SortKeys** object is a collection of **SortKey** objects that
specify the sort criteria used by a **SortPipe** object. This collection
determines the fields, the sort order within those fields, and the field
priority in which to sort the output recordset.

### Remarks

To specify a multi-field sort criterion, create a **SortKey** object for
each sort field. Append the **SortKey** objects to the **SortKeys**
collection in order of their sort priority. That is, append the
**SortKey** object for the primary sort field first, the **SortKey**
object for the secondary sort field second, and so forth.
