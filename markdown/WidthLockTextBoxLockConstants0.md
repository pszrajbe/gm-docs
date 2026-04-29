# WidthLock Property (TextBox)

::: {align="left"}
  --
  --
:::

Description

This property sets or returns the width lock definition of the TextBox
object.  Values with which to define this property are available in the
TextBoxLockConstants.

 

Syntax

[object]{.variable}.[WidthLock]{.label}

Remarks

In previous versions TextBox objects were defined as igTextBoxLockAuto
or only as igTextBoxLockExactly.

Note:  Line break characters are no longer considered in calculating the
length of a line of text.

In previous versions, if the TextBox object is defined as
igTextBoxLockExactly, the line break character element has no effect on
the width of the textbox.  If the TextBox object has a horizontal
orientation, is defined as igTextBoxLockAuto, and the longest line of
the TextBox object is terminated by a line break character (newline),
the width is now slightly smaller.
