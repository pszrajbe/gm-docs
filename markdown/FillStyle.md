# FillStyle Object

           

Description

The FillStyle object defines the fill characteristics of an enclosed
object, such as a TextBox object or a Boundary2d object.  Fill
characteristics are set and retrieved through the properties for the
FillStyle object.  Some of these properties include the pattern type,
the color, and the scale for the area fill.

The FillStyle object is created through the FillStyles collection
object, and can consist of the following pattern types:

   Solid:  The solid fill pattern type fills a region with a solid color
only.

   Hatch:  The hatch fill pattern type fills the region with a hatch
pattern.  This pattern can be customized with characteristics such as
background color, symbol spacing, and rotation.

The following illustration shows an enclosed object filled with a solid
color:

![](solidfil.jpg)

Remarks

The specification of some properties is dependent on the setting of the
PatternType property.  For example, the PatternName and FillBackground
properties are disabled if the PatternType is set to 0, which is the
value of a solid fill pattern.
