# IntersectionTypeConstants

The \"intersection\" methods return the parameter *IntersectionType*.
The table below shows the Enumeration of possible values for the return
types.

  ----------------------------- ----------- --------------------------------------------------------------------------------------------------------------
  **Name**                      **Value**   **Description**
  *gmgmsNoIntersection*           0         No intersection found.
  *gmgmsOneIntersection*          1         One intersection found.
  *gmgmsTwoIntersections*         2         Two intersections found. Only occurs with arc intersection routines.
  *gmgmsExtendedIntersection*     3         An intersection occurred and the intersection point is on the second geometry but not on the first geometry.
  *gmgmsGeometryOverlap*          4         The two geometry overlap; therefore, there is no one intersection point.
  ----------------------------- ----------- --------------------------------------------------------------------------------------------------------------
