# Locate Method

### Description

The **Locate** method populates the **LocatedObjectsCollection** object
with objects found within a specified range of a given locate point. The
locate point is specified in world coordinates (controlled by the units
of resolution of the Map View\'s active coordinate system). The actual
number of objects to be put in **LocatedObjectsCollection** depends on
the limit set in **LocatedObjectsCollection.MaxNumOfObjects** property.
It is advisable to set this property before calling **Locate** method.

The **Locate** method requires a geometry object to set the locate
range. This object can be a **PointGeometry** object, a
**RectangleGeometry** object, and so forth. The locate range is
determined by the geometry object.

The **Locate** method also requires the Map View identifier and a
**LocatedObjectsCollections** object as inputs. The Map View identifier
specifies the Map View in which the locate operation is to take place.
The **LocatedObjectsCollections** object receives the located objects.

### Syntax

object.**Locate(*GeometryObject,*** ***ViewId,** **pObject*****)**

### Elements

**object**

Required. The **SmartLocateService** object.

**GeometryObject**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** A geometry object used to set the extent of the
locate. This object can be a **GeometryPoint** object,
**RectangleGeometry** object, and so forth.

**ViewID**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** A pointer to the **MapView** object on which the
locate point is applied. If the **Locate** method is used with a
**EventControl** object event, the returned *MapviewDispatch* object can
be used.

**pObject**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The **LocatedObjectsCollection** object in which to
add the object(s) found during the locate.

### Remarks

Typically, the world coordinates and Map View pointer are returned
through the event server in response to a user action (such as a mouse
move).

The geometry object specified through the *GeometryObject* argument
determines whether the **PixelTolerance** or **FenceMode** property is
in effect. If the geometry object is a non-closed entity (such as a
point), the **PixelTolerance** property is in effect. As a result, all
objects found within the distance specified by the **PixelTolerance**
property from the geometry object are placed in the
**LocatedObjectsCollection** object.

If the geometry object is a closed object (such as a
**RectangleGeometry** object), the **FenceMode** property is in effect.
As a result, all objects inside or outside (depending on the
**FenceMode** property) the geometry object are placed in the
**LocatedObjectsCollection** object.
