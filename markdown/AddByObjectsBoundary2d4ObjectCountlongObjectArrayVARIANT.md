# AddByObjects Method (Boundaries2d)

::: {align="left"}
  --
  --
:::

Description

The AddByObjects method creates a Boundary2d object that fills a region,
which is defined by the flood point and the array of geometric objects
that are specified.

It is not necessary for the objects in the ObjectArray to be endpoint
connected or ordered in any way. This method searches through the array
and finds the objects that define the smallest closed region that
encloses the given flood point.

A dependence relationship is established between the bounding objects
and the Boundary2d object.  If one of the bounding objects is modified
after creating a Boundary2d object with this method, the Boundary2d
object attempts to recompute its geometry to fill the new region.  The
active fill style is assigned to the Boundary2d object that is created
by this method.

Note: See the Remarks section for information about using this method if
it fails to create the Boundary2d object.

Syntax

[object]{.variable}.[AddByObjects*(ObjectCount, ObjectArray, xFlood,
yFlood)*]{.label}

  ------------- ----------- -----------------------------------------------------------------------------------------------
  Parameter     Data Type   Description
  ObjectCount   long        Required. This parameter defines the number of objects that are in the ObjectArray.
  ObjectArray   VARIANT     Required. This parameter defines the array that contains references to the geometric objects.
  xFlood        double      Required. This parameter defines the X-coordinate of the flood point.
  yFlood        double      Required. This parameter defines the Y-coordinate of the flood point.
  ------------- ----------- -----------------------------------------------------------------------------------------------

Remarks

This method may fail to create the Boundary2d object if the following
occurs:

     - Elements in the ObjectArray do not form a closed boundary.

     - The flood point is outside the proposed boundary.

These conditions can be detected by verifying that a new Boundary2d
object is returned.
