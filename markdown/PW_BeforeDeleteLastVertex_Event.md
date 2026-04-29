# BeforeDeleteLastVertex Event

### Description

The **BeforeDeleteLastVertex** event is raised to indicate that the last
vertex is about to be deleted from the geometry currently being
digitized.

### Syntax

object\_**BeforeDeleteLastVertex(*CurrentGeometry, Cancel*)**

### Elements

**object**

Required. The **CustomInsertFeatureAdvisor** object

**CurrentGeometry**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The geometry currently being digitized whose last
vertex is about to be deleted.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** This argument is set by the event handler to indicate
whether or not to cancel the operation\'s deleting of the last vertex.

### Remarks
