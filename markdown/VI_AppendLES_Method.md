# Append Method

### Description

The **Append** method appends a **LegendEntry** object to the
**LegendEntries** collection. See Remarks.

### Syntax

object.**Append(*LegendEntry, BeforeIndex, AfterIndex*)**

### Elements

**object**

Required. The **LegendEntries** object.

**LegendEntry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The legend entry object to append to the
**LegendEntries** collection object.

**BeforeIndex**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The index (within the **LegendEntries** collection
object) of the legend entry in front of which to insert the new legend
entry object.

**AfterIndex**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The index (within the **LegendEntries** collection
object) of the legend entry behind which to insert the new legend entry
object.

### Remarks

In previous versions of this object, if the collection was empty, no
index could be given. However, if the collection had at least one entry
in it, it required an index to be given. Both of these requirements have
been removed. If no index is given, the item is appended at the end. If
an index is given and no items exist in the collection, the item is
appended to the collection, and the index is ignored. The act of
appending a **LegendEntry** to the collection now tests for name
uniqueness within the collection. If the name is not unique, the append
will fail.
