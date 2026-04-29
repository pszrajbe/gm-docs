# Color Property

::: {align="left"}
  --
  --
:::

Description

For most of the specified objects, the Color property sets or returns
the color in which the active object is created.  The color is created
by using the RGB function (red, green, and blue color intensities) or
with a zero-based integer, which defines the standard colors.  The Color
property is a read-write Long.

 

Syntax

[object]{.variable}.[Color]{.label}

Remarks

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insertion index.  For
FillStyle objects, the Color property returns the line or the foreground
color.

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

This property is used to specify the particular character definition
when using the SetSelect method to define a paragraph style.
