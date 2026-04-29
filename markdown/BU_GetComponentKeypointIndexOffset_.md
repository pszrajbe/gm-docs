# GetComponentKeypointIndexOffset Method

### Description

The **GetComponentKeypointIndexOffset** method returns the offset from
which keypoint indices begin for a specific component in the given
geometry object.

### Syntax

module.**GetComponentKeypointIndexOffset(*geometry, index*)**

### Elements

**module**

The **GeometryInfo** module.

**geometry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Geometry object\
***Description***: The geometry for which to get the component's
keypoint index offset.

**index**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description***: The index of a component (valid range is from 1 to
the number of components).

### Return Value

***DataType***: Long

### Remarks

A geometry object which can have component geometries (such as a
**GeometryCollection** object) contains all of the keypoints defined by
its components. It is sometimes necessary to find out what the index of
a keypoint defined by a certain component is in the scope of the parent
geometry. For example, a certain **GeometryCollection** object, P,
contains two components C1 and C2. C1 (a **PolylineGeometry**) has 5
keypoints, and C2 (an **ArcGeometry**) has 3 keypoints. Therefore P has
a total of 8 keypoints. To find the index of C2's second keypoint within
the scope of P, you can use **GetComponentKeypointIndexOffset**. The
keypoint index offset for C2 in this case would be 5 (because C1 has 5
keypoints). So C2's second keypoint has an index of 7 ( 2 + 5) with
respect to the list of keypoints in P.
