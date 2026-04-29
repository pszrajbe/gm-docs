# ExtendGeometry Method

### Description

The **ExtendGeometry** method adds a new geometry object to a geometry
collection that has previously been appended to the
**GeometryDigitizeService** object. For example, this method digitizes a
discontiguous collection of **PolylineGeometry** objects.

### Syntax

object.**ExtendGeometry(*Item, NewGeometry, IsEmpty*)**

### Elements

**object**

Required. The **GeometryDigitizeService** object.

**Item**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description***: The existing geometry collection object in the
**GeometryDigitizeService** to extend. The item can be designated by the
variable used for the geometry object when it was appended to the
service or by its index within the service.

**NewGeometry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description***: The geometry object that is to be added to the
existing geometry collection.

**IsEmpty**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description***: A Boolean flag specifying whether the new geometry
object is empty (**True**) or contains existing data (**False**). The
default value is True - the new geometry does not contain any existing
data.

### Remarks

The new geometry object becomes the target for any future calls to
**DynamicPoint**, **AppendPoint**, or **RemoveLastPoint**. When
**RemoveLastPoint** is called on an empty geometry object that has been
added to a geometry collection, the geometry object is removed from the
collection and the **RemoveLastPoint** call is applied to the last
remaining geometry object in the collection.
