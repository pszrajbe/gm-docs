# Collate Property

::: {align="left"}
  --
  --
:::

Description

The Collate property sets or returns a Boolean value that defines
whether sheets of the document are collated when printed.  If this
property is set to True, the sheets are collated.  If this property is
set as False, the default, the sheets are not collated.

Syntax

[object]{.variable}.[Collate]{.label}

Remarks

For example, if the Copies property is defined as 2, a three-sheet
document will be printed in the following order according to whether the
Collate property is True or False:

When Collate is True:  Sheet1, Sheet2, Sheet3, Sheet1, Sheet2, Sheet3

When Collate is False:  Sheet1, Sheet1, Sheet2, Sheet2, Sheet3, Sheet3
