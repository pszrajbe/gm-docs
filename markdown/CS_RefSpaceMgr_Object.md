# RefSpaceMgr Object

### Description

The **RefSpaceMgr** object defines a set of reference spaces based on a
common geodetic datum and a set of algorithms for transforming
coordinate points among the members of that local set of reference
spaces. The reference spaces defined are the following:

- Spheroid (geographic reference space).
- Geocenter (geocentric reference space).
- Projection plane (projected reference space).
- Scaled paper reference space.

Methods for the **RefSpaceMgr** object perform the following actions
using these reference spaces:

- Transform a single point or an array points between geographic,
  geocentric, projected and paper spaces.
- Check for a valid transformation.
- Return the meridian convergence.

Properties provide the following information about the reference space
manager:

- Its geographic reference space.
- Its projection reference space.
- Its paper reference space.
- Its units and formatting specification.

### Remarks
