# CoordSystem Object

### Description

The **CoordSystem** object defines characteristics of a GIS coordinate
system. These characteristics include the storage resolution, range and
tie to the projection, geographic, or geocentric reference spaces.

The **CoordSystem** object binds the storage to one of these reference
spaces and specifies the characteristics of the bond.

Methods and properties for the **CoordSystem** object provide
information about the coordinate system. Methods perform the following
actions on the coordinate system:

- Set and return the center of the storage. The center can be set as a
  geocentric, geographic, paper, or projection point.
- Clone the **CoordSystem** object.
- Copy the **CoordSystem** object's definition into another existing
  **CoordSystem** object.
- Set and return the horizontal and vertical resolutions. Horizontal
  resolutions can be defined by an angle along the ground, by ground
  distance, or by paper distance. Vertical resolutions can be defined by
  height or paper height values.
- Transform a single point or an array of points between storage,
  geographic, geocentric, projected and paper spaces.
- Format coordinate system parameters into a GDO GCoordinate System
  table row.
- Load coordinate system parameter values from a GDO GCoordinate System
  table row.
- Load coordinate system parameter values from a Coordinate System File
  (.csf) or Microstation design file.
- Save coordinate system parameter values to a Coordinate System File
  (.csf).
- Change the GUID.
- Check for a valid transformation.
- Compare the coordinate system with another coordinate system to
  determine if the two are essentially or exactly identical.

Properties provide the following information about the coordinate
system:

- Specify and return the GUID and GUID type.
- Return the storage-to-paper-scale or storage-to-projection-scale
  value.
- Specify and return the base storage type.
- Specify and return the approximate vertical center of the storage as a
  height value.
- Specify and return a name.
- Specify and return a description.
- Specify and return the 4 by 4 matrix which transforms between storage
  coordinates and computation base coordinates for the chosen base
  storage type.

The **CoordSystem** object contains a **RefSpaceMgr** object. In turn,
the **RefSpaceMgr** object contains objects to define the unit format
specifications, geographic space, projection space, and paper space.

### Remarks

A **CoordSystem** object often resides as the base **CoordSystem**
object of a **CoordSystemsMgr** object or in an **AltCoordSystemPath**
object.
