# BeginMove Method

### Description

The **BeginMove** method initiates the move geometry action. It is one
of two methods required to move all or part of a geometry object. The
other required method is the **EndMove** method. This method completes
the move.

The **BeginMove** method requires a reference point as input. This
reference point is the start point of the move.

### Syntax

object.**BeginMove(*point*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Point**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The reference point (\"from point\") for the move.

### Remarks

The move action is performed on all selected keypoints. Therefore, the
geometry object cannot be moved unless it is appended to the
**GeometryEditService** object and one or more keypoints have been
selected.

The **Move** method can be called to show the dynamics of the move
action. Typically, this method is used in a **MouseMove** event.
