# FillColor Property

::: {align="left"}
  --
  --
:::

Description

The FillColor property sets or returns the color in which to fill the
background of a specific object.  The color is created with the RGB
function (red, green, and blue color intensities) or with a zero-based
Integer which defines the standard colors.  The FillColor property is a
read-write Long.

Besides a solid fill type, the fill color can be set to a value of -2 or
none.   The default setting of none produces a transparent background.

 

Syntax

[object]{.variable}.[FillColor]{.label}

Remarks

This property retrieves the current fill color for the object.  When
this property is set, the fill color defined in the Fill Style is
overridden.  This property applies to all fill types.  Legal values for
the fill color include all normal color values and one special value
that is used to define the transparent fill color (-2).

This property retrieves the current fill color for the object.  When
this property is set, the fill color defined in the Fill Style is
overridden.  This property applies to all fill types.  Legal values for
the fill color include all normal color values and one special value
that is used to define the transparent fill color (-2).

Methods and properties that accept a color specification expect a number
that defines an RGB color value.  An RGB color value specifies the
relative intensity of red, green, and blue that displays a specific
color.  The value for any argument to RGB that exceeds 255 is assumed to
be 255.

The following table lists standard colors and the red, green, and blue
values that they include:

     Color     Red     Green     Blue

\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~

      Black      0           0           0

        Blue      0           0          255

     Green      0         255          0

       Cyan      0         255        255

        Red    255         0            0

Magenta    255         0          255

     Yellow    255       255          0

      White    255       255       255
