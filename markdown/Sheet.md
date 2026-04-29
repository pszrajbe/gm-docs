# Sheet Object

           

Description

The Sheet object defines a sheet in a Document object.  A sheet
typically is the container that holds graphic objects.  The Sheet
object\'s methods and properties provide the ability to set dimensions
and the perform define scaling to be able to display graphics by
design.  Each Sheet object can have its own collection of elements, such
as lines, arcs, and circles.

The Sheet object provides Automation in which to perform graphic
locates.  The LocateTree object, LocateNodes object, and the
LocateFilter object are available to perform locate Automation.  For
complete control of locate, call the Locate and the FenceLocate methods
of the Sheet object.  The Application object provides the
CreateLocateFilter method to construct the LocateFilter object, which is
used to control the types of objects that are returned through the
Locate and FenceLocate methods.  Use the methods and properties of the
LocateTree and the LocateNodes objects to traverse the tree.
