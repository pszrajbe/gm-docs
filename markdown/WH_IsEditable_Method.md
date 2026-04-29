# IsEditable Method

### Description

The **IsEditable** method determines if a specified action would result
in an invalid geometry. Typically, this method is called before
attempting to insert or delete vertices, move a keypoint, or move the
entire geometry.

The **IsEditable** method requires two inputs. The first input specifies
the geometry object receiving the action. The geometry object must be
currently appended to the **GeometryEditService** object. It can be
specified by its variable or by its index within the
**GeometryEditService** object.

The second input is the action to be tested. Actions include inserting a
vertex, deleting a vertex, moving a keypoint, or moving the geometry.
The action is specified by a constant.

### Syntax

object.**IsEditable(*Item, action*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Item**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** A specific geometry object in the
**GeometryEditService** object. The item can be designated by the
variable used for the geometry object when it was appended to the
collection or by its index within the collection.

**action**

***I/O***: Input ***R/O:*** Required ***DataType:*** Integer\
***Description:*** The action to be tested. The action is specified by
the name or Integer value of the corresponding Geometry Edit constant.

[![](list.gif){border="0" width="12"
height="11"}](WH_untitled00000136.htm) Select to display values for this
argument.

### Return Value

***DataType:*** Boolean\
***Description:*** Returns a **True** value if the specified action can
be performed on the geometry. Otherwise, this method returns a **False**
value.

### Remarks
