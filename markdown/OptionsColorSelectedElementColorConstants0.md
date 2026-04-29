# OptionsColorSelectedElement Property

::: {align="left"}
  --
  --
:::

Description

The OptionsColorSelectedElement property sets or returns the color of an
element when the element is selected.  This value is a read-write Long
that is created by using the RGB function (red, green, and blue color
intensities) or with a zero-based integer, which defines the standard
colors.

 

Syntax

[object]{.variable}.[OptionsColorSelectedElement]{.label}

Remarks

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
