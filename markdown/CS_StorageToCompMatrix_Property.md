# StorageToCompMatrix Property

### Description

The **StorageToCompMatrix** property defines the transformation from
storage coordinates to computational base coordinates. The 4 x 4 matrix
consists of an array of 16 Double values arranged in column-major order.

### Syntax

object.**StorageToCompMatrix**

### Elements

**object**

Required. The **CoordSystem** object.

### DataType

Read-write Variant

### Remarks

This property's array implementation is an exception to OLE Automation
rules that can cause problems in certain cases for Automation
programming hosts. In VB, for example, if a **CoordSystem** object is
strong-typed ("Dim VariableName As CoordSystem"), then an attempt to
access the **StorageToCompMatrix** property with this variable will not
compile. This can be worked around in VB by declaring the variable "As
Object" (weak-typed) or by using a temporary weak-typed variable.

The following is a definition of computational base coordinates per
storage type (as defined by the **BaseStorageType** property):

  -----------------------------------------------------------------------
  **Projected Storage\**

  -----------------------------------------------------------------------

  ----------------------------------- -----------------------------------
  Storage Coordinate\                 Definition of the corresponding
                                      computational base coordinates\

  x\                                  Projected X coordinate in meters\

  y\                                  Projected Y coordinate in meters\

  z\                                  Height coordinate in meters. The
                                      type of height (orthometric,
                                      geometric, or unknown) is defined
                                      by the **HeightStorageType**
                                      property.\
  ----------------------------------- -----------------------------------

  -----------------------------------------------------------------------
  **Geographic Storage\**

  -----------------------------------------------------------------------

  ----------------------------------- -----------------------------------
  Storage Coordinate\                 Definition of the corresponding
                                      computational base coordinates\
                                      \

  x\                                  Longitude coordinate in radians\

  y\                                  Latitude coordinate in radians\

  z\                                  Height coordinate in meters. The
                                      type of height (orthometric,
                                      geometric, or unknown) is defined
                                      by the **HeightStorageType**
                                      property.\
  ----------------------------------- -----------------------------------

  -----------------------------------------------------------------------
  **Geocentric Storage\**

  -----------------------------------------------------------------------

  ----------------------------------- -----------------------------------
  Storage Coordinate\                 Definition of the corresponding
                                      computational base coordinates\
                                      \

  x\                                  Geocentric X coordinate in meters\

  y\                                  Geocentric Y coordinate in meters\

  z\                                  Geocentric Z coordinate in meters\
  ----------------------------------- -----------------------------------
