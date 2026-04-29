# BorderLineColor Property

::: {align="left"}
  --
  --
:::

Description

The BorderLineColor property sets or returns the color that is used to
draw the text box border.  The color is created with the RGB function
(red, green, and blue color intensities) or with a zero-based Integer
that defines the standard colors.  The BorderLineColor property is a
read-write Long.

 

Syntax

[object]{.variable}.[BorderLineColor]{.label}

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
