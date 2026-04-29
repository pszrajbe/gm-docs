# AttributeSets Property

::: {align="left"}
  --
  --
:::

Description

The AttributeSets property allows you to access the Attribute objects of
specified host objects by returning the AttributeSets object for those
host objects.  This AttributeSets object returned is specified by the
Name argument.

The AttributeSets property returns the collection of AttributeSet
objects that belong to the active Sheet object.  The AttributeSets
collection object identifies which attribute sets are connected to a
specific host object.

Syntax

[object]{.variable}.[AttributeSets]{.label}

Remarks

The AttributeSet object functions as a collection of attributes of the
object.  Dynamic attributes or properties can be added to the attribute
sets, and they can be accessed by specifying the host object.

The AttributeSets object defines the properties of the objects.
