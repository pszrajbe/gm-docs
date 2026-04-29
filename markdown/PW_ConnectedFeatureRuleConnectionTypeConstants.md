# ConnectionType Constants

  --------------------------- ----------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Name**                    **Value**   **Description**
  gmcfrctEndpointToOrigin     1           An endpoint of the linear feature must be connected to the origin of the point feature. The "FROM" and "TO" features must be of gdbLinear and gdbPoint geometry types, respectively.
  gmcfrctOriginToEndpoint     2           The origin of the point feature must be connected to an endpoint of the linear feature. The "FROM" and "TO" features must be of gdbPoint and gdbLinear geometry types, respectively.
  gmcfrctOriginToOnLine       3           The origin of the point feature must be connected to any point on the linear feature. The "FROM" and "TO" features must be of gdbPoint and gdbLinear geometry types, respectively.
  gmcfrctOnLineToOrigin       4           Any point on the linear feature must be connected to the origin of the point feature. The "FROM" and "TO" features must be of gdbLinear and gdbPoint geometry types, respectively.
  gmcfrctEndpointToOnLine     5           An endpoint of the FROM linear feature must be connected to any point on the TO linear feature. The "FROM" and "TO" features must be of gdbLinear geometry type.
  gmcfrctOnLineToEndpoint     6           Any point on the FROM linear feature must be connected to an endpoint of the TO linear feature. The "FROM" and "TO" features must be of gdbLinear geometry type.
  gmcfrctInteriorToOrigin     7           The area feature must contain the origin of the point feature (inside the area boundary). The "FROM" and "TO" features must be of gdbAreal and gdbPoint geometry types, respectively.
  gmcfrctOriginToInterior     8           The origin of the point feature must be contained by the area feature (inside the area boundary). The "FROM" and "TO" features must be of gdbPoint and gdbAreal geometry types, respectively.
  gmcfrctBoundaryToOrigin     9           Any point on the boundary of the area feature must be connected to the origin of the point feature. The "FROM" and "TO" features must be of gdbAreal and gdbPoint geometry types, respectively.
  gmcfrctOriginToBoundary     10          The origin of the point feature must be connected to any point on the boundary of the area feature. The "FROM" and "TO" features must be of gdbPoint and gdbAreal geometry types, respectively.
  gmcfrctBoundaryToEndpoint   11          Any point on the boundary of the area feature must be connected to an endpoint of the linear feature. The "FROM" and "TO" features must be of gdbAreal and gdbLinear geometry types, respectively.
  gmcfrctEndpointToBoundary   12          An endpoint of the linear feature must be connected to any point on the boundary of the area feature. The "FROM" and "TO" features must be of gdbLinear and gdbAreal geometry types, respectively.
  gmcfrctEndpointToEndpoint   13          An endpoint of a ("FROM") linear feature must be connected to an endpoint of another ("TO") linear feature. The "FROM" and "TO" features must be of gdbLinear types.
  --------------------------- ----------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
