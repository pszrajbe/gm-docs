# Append Method

### Description

The **Append** method adds a **SortKey** object to the **SortKeys**
collection.

### Syntax

object.**Append(*pSortKey*)**

### Elements

**object**

Required. The **SortKeys** object.

**pSortKey**

***I/O***: Input ***R/O:*** Required ***DataType:*** SortKey object\
***Description:*** The **SortKey** object to add to the collection

### Remarks

The order in which the **SortKey** objects are appended in the
**SortKeys** collection determine the priority in which the output
recordset is sorted. The first **SortKey** object in the collection
specifies the primary sort field.
