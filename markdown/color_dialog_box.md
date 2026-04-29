## Color Dialog Box {#t130903 .heading2}

This dialog box displays 256 available colors for defining and
maintaining a palette of colors relevant to GIS mapping.  The caption of
the dialog box changes according to the currently open color palette
(the caption contains the name of the palette).

### Dialog Box Options {#dialog-box-options .heading3}

**Color cells**

Click on a color cell to make it the active color.  You may right click
on a color cell to access a right-click menu that allows you to modify
the definition of the selected color.

**Edit Color**

Select to open the common Microsoft **Color** dialog box and to modify
the definition of the active color.  (You may also access this option by
right clicking on a color cell.)  Note that the active color might not
be visible in the currently loaded palette, but it is passed on to the
Microsoft **Color** dialog box so that you can edit a color that does
not exist in the palette.

**Ramp**

Select to open the **Ramp Colors** dialog box, which allows you to ramp
the cells from the start color to the end color so that the colors will
have a smooth transition from the first to the last color.

**Load**

Select to display the common **Open** dialog box and to choose a color
palette file.  Color palette files can be loaded from GeoMedia XML
format, MicroStation Color Table format, or InterPlot Color Library
format.  When the **Color** dialog box appears, if the default color
palette file of the GeoWorkspace cannot be loaded, the **Open** dialog
box will appear so that you can choose a color palette file.

**Save**

Click to save a color palette.  Files are only saved in GeoMedia XML
format.  When **Save** is selected, if the current color palette is XML,
the file is written to disk where the path is saved internally.  If the
current file is in MicroStation or InterPlot format, the **[Save
As](save_as_common_dialog_box.htm "Save As (Common) Dialog Box"){#h130906
.jumptemplate target="_self"}** dialog box appears with the default file
name and the path being the same as the file that was opened, but with a
*.xml* extension.  If there is no current color palette open, the **Save
As** dialog box appears so that you can specify a file name.

**Save As**

Click to open the **Save As** dialog box and to save the color palette
file under a different name.

**OK**

Click to dismiss the dialog box and to accept the active color.  If
there are any unsaved changes to the palette, you will be prompted to
save them.

**Cancel**

Click to dismiss the dialog box without accepting the active color.  If
there are any unsaved changes to the palette, you will be prompted to
save them.
