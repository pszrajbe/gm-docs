# CustomEditGeometryAdvisor Object

### Description

**Note:** This object is used only with Advanced Feature Model (AFM)
add-on applications.

GeoMedia Professional has commands that allow users to manipulate
geometries in a variety of ways, such as Delete Geometry, EditGeometry,
Move, ReverseDirection, Trim, Extend, Partial Delete, Rotate, and Spin.
The functionality of these types of commands is implemented in the
EditGeometry operation. Commands that implement the functionality in the
EditGeometry operation use the operation. This provides some flexibility
for the user to customize the functionality of these commands by
providing a different EditGeometry operation or, more likely, by writing
a custom event handler to override or extend the behavior of this
EditGeometry operation.

The EditGeometry operation modifies the geometry of a single geometry
field of a feature instance. In addition, it also provides the events
that allow the user to customize specific behavior in various locations
through the use of the **CustomEditGeometryAdvisor** object. The type of
edit to perform with the EditGeometry operation will be controlled by
**EditType**, a property of the **CustomEditGeometryAdvisor**. Note that
the command still has to perform some of this work so that it can show
the correct editing dynamics. The purpose of this operation is to
provide the user notification of which type of edit is being performed
and to allow the user to influence the results of the edit. It performs
a database update.

The **CustomEditGeometryAdvisor** object is created by the EditGeometry
operation and is used by it to communicate with a custom event handler.
The **CustomEditGeometryAdvisor** object also implements the
CustomEditGeometryManager interface, which the EditGeometry operation
uses. The CustomEditGeometryManager interface is used for raising events
from the EditGeometry operation to a custom event handler and for
setting properties on the **CustomEditGeometryAdvisor**. The
EditGeometry operation can have multiple custom event handlers and can
communicate with each event handler through a separate
**CustomEditGeometryAdvisor**.

### Remarks
