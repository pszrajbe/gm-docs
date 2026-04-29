# PrintToFile Property

::: {align="left"}
  --
  --
:::

Description

The PrintToFile property is a read-write Boolean value that defines
whether to print to a file.  If this property is set to True, printer
output is directed to a file.  If this is set to False, the default, the
document is printed according to the definition of the printer that is
associated with the Printer object.

Syntax

[object]{.variable}.[PrintToFile]{.label}

Remarks

Specify the filename of the file by using the PrintToFileName property
of the Printer object.  To print to a file, set the PrintToFile property
to True and call one of the printing methods of the Printer object such
as, PrintAllSheets, PrintSelectedSheets, PrintSheet, or PrintArea.
