## Print Layout Window Dialog Box {#t132161 .heading2}

Select ![Application button](o441016.png){#f441016
.hgdalloutputslinkedgeomediatemplate height="24" width="45" vspace="0"
hspace="0" align="bottom" border="0"} **[\>
Print](printing_layout_sheets.htm "Printing Layout Sheets"){#h132162
.jumptemplate target="_self"}** when a layout window is active to open
this dialog box. Use the **Print Layout Window** dialog box to set
printer and print range options to generate output of one or more sheets
in the layout window.

### Dialog Box Options {#dialog-box-options .heading3}

**Printer**

Controls how the data in the layout window is printed.

**Name**

Specifies the printer you want to print to. You can select from a list
of all the configured printers available for printing.

**Properties**

Accesses the **[Printer\'s
Properties](document_properties_dialog_box.htm "Document Properties Dialog Box"){#h132163
.jumptemplate target="_self"}** dialog box, whose options vary based on
the printer selected.

**Status**

Displays the current status of the selected printer. This area is
read-only.

**Type**

Displays the type of printer currently selected. This area is read-only.

**Where**

Displays the printer path or location for the currently selected
printer. This area is read-only.

**Comment**

Displays any comments you input during printer configuration. This area
is read-only.

**Print to file**

Select this check box to print to a file.

**Print Range**

Specifies what contents of the layout will be printed. Only one option
may be selected at a time.

**All sheets**

Select to print all visible layout sheets.

**Selected sheet**

Select to print the active layout sheet.

**Print area**

Select to define a print area within a user-defined rectangle on the
active layout sheet.

**Sheets**

Select to enter sheet numbers and/or sheet ranges to be printed on
separate pieces of paper. Enter the sheet numbers and/or a range of
sheet numbers in the text box beside the option button. The numbers
refer to the logical sheet number listed in the **Layout Window
Properties** dialog box.

**Copies**

Sets options for the number of copies you want to print.

**Number of copies**

Specifies the number of copies you want to print.

**Collate**

Organizes sheets when you print multiple copies. This option is enabled
only if it is supported by the selected printer. It is also disabled if
the **Selected Sheet** or **Print Area** options are selected.

**Print Quality**

Position the slider to the appropriate print quality.  There are five
possible settings ranging from **Draft** to **Best**, allowing you to
control the trade-off between print quality and print performance.  When
transparency or translucency is involved in the sheet, the setting is
applied to the entire map window graphics on the sheet.  Otherwise, the
setting is applied to the images, if any, of the map window graphics.
 When the slider is positioned at **Best**, current resolution of the
destination device context and full color range of the map window
graphics are used for printing.  When the slider is positioned at the
other settings, decimations in color depth and/or spatiality are adopted
in degrees, varying with the positions.  The default setting of the
slider is **Normal**.  The quality settings are described in the
following table:

  ------------- ------------------- -------------------
  **Setting**   **Pixel Quality**   **Color Quality**
  Best          100%                24 bit
                100%                16 bit
  Normal        50%                 16 bit
                50%                 8 bit
  Draft         10%                 8 bit
  ------------- ------------------- -------------------

**Print multiple sheets per page**

Check to print multiple sheets on a form.  This option is enabled only
if more than one sheet is to be printed.

**Size**

Shows the form sizes available with the current printer.  Select a size
from the drop-down list.  The selected form size has a one-to-one
correspondence to the value set in **Printer Properties**.  When
checked, the sheets will be combined so that several sheets are printed
on each form. The sheets will be printed in the standard order
(dependent on the collate option) and will be arranged in rows and
columns. The number per row and column will be dependent upon the
maximum number of sheets that will fit on a form. The left and right
sheets will be printed at the edge and the rest of the sheets will
evenly spaced across the rows.

**Options**

**Pure Black and White**

Select to print black and white documents.  Note that only graphics that
are placed on the layout sheet are printed in black.  All inserted
objects and graphics within layout frames will be printed in their
original colors and will not honor the **Pure Black and White** setting.

**Settings**

Select to open the
**[Settings](settings_dialog_box.htm "Settings Dialog Box"){#h132169
.jumptemplate target="_self"}** dialog box and to edit the scale or
origin information.
