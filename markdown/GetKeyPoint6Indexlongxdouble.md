# GetKeyPoint Method

::: {align="left"}
  --
  --
:::

Description

The GetKeyPoint method returns information about the specified keypoint
on a graphic object.  This method takes an index as input and returns X,
Y, Z coordinates, the keypoint type, and the handle type.

Syntax

[object]{.variable}.[GetKeyPoint*(Index, x, y, z, KeyPointType,
HandleType)*]{.label}

  -------------- -------------- --------------------------------------------------------------------------------------------
  Parameter      Data Type      Description
  Index          long           Required. This value, zero-based, specifies the keypoint of which information is returned.
  x              double         Required. This value returns the X-coordinate of the keypoint and handle.
  y              double         Required. This value returns the Y-coordinate of the keypoint and handle.
  z              double         Required. This value returns the Z-coordinate of the keypoint and handle.
  KeyPointType   KeyPointType   Required. This parameter returns the value containing the keypoint type.
  HandleType     HandleType     Required. This parameter returns the value for the type of handle.
  -------------- -------------- --------------------------------------------------------------------------------------------

Remarks

For the Symbol2d object, this method returns specific information
regarding the origin of the symbol.  This method provides the means by
which to return the correct origin of the Symbol2d object since it
allows the original origin definition to be applied.

The KeyPointType value, igKeyPointMiddle, and Index = 0, defines the
Symbol2d origin.

Note:  For the Symbol2d object, the GetOrigin method returns only the
translated matrix of the Symbol2d object and not the actual origin.
