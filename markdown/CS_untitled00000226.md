# LeastSquaresHomogeneousMatrix Constants

### Description

The **LeastSquaresHomogeneousMatrixConstants** enumeration is used with
the **LeastSquares.HomogeneousParamMatrixType** property as the list of
options available for specifying the orientation type of the homogeneous
matrix returned by the **LeastSquares.HomogeneousParameterMatrix**
property.

### Remarks

A left-handed matrix is often used when one of the systems references a
raster space, where the y axis increases in magnitude in the down
direction.

**Constant Value Meaning**

*cslshmRightHanded* 0 The matrix has right-handed orientation.

***cslshmLeftHanded*** 1 The matrix has left-handed orientation.
