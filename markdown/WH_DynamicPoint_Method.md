# DynamicPoint Method

### Description

The **DynamicPoint** method renders the geometry object(s) currently
appended to the **GeometryDigitizeService** object using a temporary
(dynamic) point. The geometry is rendered according to the style(s)
associated with it when it was appended to the collection.

Like the **AppendPoint** method the **DynamicPoint** method requires a
predefined **Point** object as input. Also, like the **AppendPoint**
method, the **DynamicPoint** method can apply the temporary point to all
geometry objects in the **GeometryDigitizeService** collection or to an
individual geometry object in that collection. However, in contrast to
the **AppendPoint** method, the **DynamicPoint** method does not add the
point to the collection.

### Syntax

object.**DynamicPoint(*point, Item*)**

### Elements

**object**

Required. The **GeometryDigitizeService** object.

**point**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The **Point** object serving as the temporary point.

**Item**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The specific geometry object in the
**GeometryDigitizeService** object that is to receive the temporary
point. The item can be designated by the variable used for the geometry
object when it was appended to the collection or by its index within the
collection.

### Remarks

Typically, the **DynamicPoint** method is called during a **MouseMove**
event to preview the next geometry point before appending the point to
the **GeometryDigitizeService** object. This event assigns the current
coordinates to the temporary point. As the mouse moves the coordinates
of the temporary point change. As a result, the geometry is dynamically
rendered (a rubber-banding effect).

To see the geometry in the Map View, the **DynamicPoint** method should
be used after the first point has been appended to the
**GeometryDigitizeService** object.
