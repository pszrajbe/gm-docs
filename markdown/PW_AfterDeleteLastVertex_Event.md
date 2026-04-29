# AfterDeleteLastVertex Event

### Description

The **AfterDeleteLastVertex** event is raised to indicate whether or not
the process of deleting the last vertex from the geometry currently
being digitized was performed. If the process was performed, it does not
necessarily mean that the last vertex was deleted.

### Syntax

object\_**AfterDeleteLastVertex(*Canceled, LastVertexDeleted,
CurrentGeometry*)**

### Elements

**object**

Required. The **CustomInsertFeatureAdvisor** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not the last vertex was deleted
from the geometry currently being digitized.

**LastVertexDeleted**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** If the *Canceled* argument is False, this argument
indicates whether or not the last vertex was deleted from the geometry
currently being digitized. If the *Canceled* argument is True, this
argument is False.

**CurrentGeometry**

***I/O***: Input ***R/O***: Required ***DataType***:Object\
***Description:*** If the *Canceled* argument is False, and the
*LastVertexDeleted* argument is True, this argument is the geometry
currently being digitized after the last vertex was deleted. If the
*Canceled argument* is True, or the *LastVertexDeleted* argument is
False, this argument is null.

### Remarks
