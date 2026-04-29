# ForwardInputSpaceEllipsoidStr Property

### Description

The **ForwardInputSpaceEllipsoidStr** property sets the forward input
space reference ellipsoid used by the **StandardMolodensky** object by
specifying a character string from a standard list of ellipsoid
character string names. This property also returns the character string
for the currently assigned forward input space reference ellipsoid.

If using the **ForwardInputSpaceEllipsoidStr** property to set the
forward input space reference ellipsoid, the string assigned to this
property must be an alpha-numeric character string that matches one of
those within the **EllipsoidStrings** collection.

### Syntax

object.**ForwardInputSpaceEllipsoidStr**

### Elements

**object**

Required. The **StandardMolodensky** object.

### DataType

Read-write String

### Remarks

The Standard Molodensky forward input space reference ellipsoid will be
set automatically when the datum transformation\'s forward input space
geodetic datum is set, provided that datum is not explicitly undefined
or user-defined. Because a named horizontal datum has this ability to
automatically set Standard Molodensky ellipsoid information, a named
datum is preferable to the user-defined datum setting.
