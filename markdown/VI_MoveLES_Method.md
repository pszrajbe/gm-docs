# Move Method

### Description

The **Move** method moves a **LegendEntry** object to a different
position in the collection. An index must be specified as a location
within the collection in which to move the legend entry in front of or
behind.

### Syntax

object.**Move(*LegendEntry, BeforeIndex, AfterIndex*)**

### Elements

**object**

Required. The **LegendEntries** object.

**LegendEntry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The legend entry object to move.

**BeforeIndex**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The index (within the **LegendEntries** collection
object) of the legend entry in front of which to move the new legend
entry object.

**AfterIndex**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The index (within the **LegendEntries** collection
object) of the legend entry behind which to move the new legend entry
object.

### Remarks

The **Move** method requires a *BeforeIndex* or an *AfterIndex*
argument, but not both.
