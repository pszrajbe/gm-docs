# EndMove Method

### Description

The **EndMove** method completes the move geometry action. This method
requires a **Point** object as input. This point serves as the stop
point of the move.

As a result of the **EndMove** method, the geometry is moved at a
distance and direction that is determined by the start point (specified
in the **BeginMove** method) and the stop point.

### Syntax

object.**EndMove(*point*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Point**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The stop point (\"to point\") for the move.

### Remarks

The **EndMove** method must be called after the **BeginMove** method has
been called. Otherwise, an error results.
