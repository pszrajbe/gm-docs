# LayerIsFrozen Property

### Description

The **LayerIsFrozen** property controls the visibility of a layer in an
AutoCAD session by indicating whether the layer is frozen or thawed. If
the layer is frozen, objects on that layer are invisible and do **not**
regenerate during ZOOM and PAN operations. The layer is thawed by
default.

### Syntax

object.**LayerIsFrozen**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Read-Write Boolean

### Remarks

The default value is False.
