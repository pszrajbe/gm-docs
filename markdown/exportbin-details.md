##### Export Layer to Raw Binary Format {#t367156 .heading5}

On the **Grid** tab, in the **Layer** panel, click **Layer \> Export to
File.**

To export a Grid Analysis layer to uncompressed, raw binary (BIN)
format, the user must specify a name and location for the exported file,
as well as number of bytes per pixel, integer or floating point format,
byte order, and computing platform format.

### Size/Format options {#sizeformat-options .heading3}

The Size/Format option specifies the number of bytes per pixel as well
as the format of each pixel (integer/fixed point or floating point).
Options are: 1-byte/Fixed, 2-bytes/Fixed, 4-bytes/Fixed, 4-bytes/Float.
Be sure to choose a size that is large enough to store the data values
of the exported grid layer. If the range of values is unknown, choose
4-bytes/Float.

If the grid layer being exported contains floating point values, it must
be exported using a floating point format. To export a floating point
layer in integer format, use the Calculator window TRUNC function to
create a grid layer in fixed point format.

### Byte Order options {#byte-order-options .heading3}

When the Macintosh/Motorola byte order is chosen, the exported file will
be in a format that can be used by Macintosh/Motorola applications on a
Macintosh compatible machine. When the Windows/Intel byte order is
chosen, the resulting file can be read by Windows/Intel applications on
a Windows compatible machine.

### Recode VOID as parameter {#recode-void-as-parameter .heading3}

This parameter specifies the numeric value assigned to cells that, in
the grid layer being exported, have data value VOID. This value should
not already appear as a data value in the Grid Analysis layer.
