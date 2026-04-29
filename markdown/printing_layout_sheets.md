#### Printing Layout Sheets {#t132159 .heading4}

Use **File \> Print** when a layout window is active to generate
hard-copy or soft-copy output of one or more layout sheets in a layout
window. Printing layout sheets follows standard Windows printing
procedures and interfaces, but it is somewhat different from printing
map windows and data windows. Options include defining the printer,
print range, number of copies, print multiple sheets per page, and
additional properties and settings. For the print range, you can select
the active layout sheet, all visible layout sheets, or selected visible
layout sheets by using the logical numbers identified on the **Layout
Window Properties** dialog box. For multiple sheets per page, you can
perform plot nesting; choosing the finished paper size, where the
selected sheets will be grouped together on a single plot.  The
parameters available in the **Document Properties** dialog box are
determined by the printer driver used when creating the printer.  Once
you have chosen the appropriate options and parameters, you can print
the layout sheet to a printer, a plotter, or a file.

You can combine multiple sheets into a single plot by selecting the
**Print multiple sheets per page on** check box on the **Print Layout
Window** dialog box and then defining the finished paper size. This
option is only enabled if more than one sheet is selected for printing,
or if the number of copies is greater than one.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When printing multiple sheets, the
graphic preview on the **Settings** dialog will provide a preview of
each of the sheets that it can fit on the defined paper size. If only
one sheet is visible in the preview, it means that the size of the
finished paper defined can only accommodate a single layout sheet. To
get around this, either increase the finished paper size on the **Print
Layout Window** dialog, or change the plot scale by reducing the print
magnification on the **Settings** dialog until multiple sheets appear in
the preview.

1.  Select the appropriate layout window as the active window.

2.  Select ![Application button](o441029.png){#f441029
    .hgdalloutputslinkedgeomediatemplate height="24" width="45"
    vspace="0" hspace="0" align="bottom" border="0"} **\> Print**.

3.  Select the appropriate **Printer**, **Print Range**, **Copies**,
    **Print multiple sheets per page**, and **Options** parameters on
    the **[Print Layout
    Window](print_layout_window_dialog_box.htm "Print Layout Window Dialog Box"){#h132160
    .jumptemplate target="_self"}** dialog box.

4.  *Optional:* To review and/or edit printer properties, click
    **Properties** to open the **[Document
    Properties](document_properties_dialog_box.htm "Document Properties Dialog Box"){#h132163
    .jumptemplate target="_self"}** dialog box.

5.  Identify the **Print Range** that you want to print.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Selecting the
    **Print Area** option disables the **Settings** button.

6.  Specify the **Number of copies** to print.

7.  Set the **Print Quality**.

8.  *Optional:*  Check the **Print multiple sheets per page on** check
    box; then select the **Size** from the drop-down list.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}This option is only
    available if more than one sheet will be printed.

9.  *Optional:*  Check the **Pure Black And White** check box.

10. *Optional:* Click **Settings** to edit scale and origin information
    on the
    **[Settings](settings_dialog_box.htm "Settings Dialog Box"){#h132169
    .jumptemplate target="_self"}** dialog box.

11. Type the appropriate print magnification.

12. Select the **Center** check box to position the print area center to
    the center of the printer paper.  Otherwise, the paper is positioned
    according to the X,Y settings, whose default is 0,0 (the upper left
    being the default origin).

    OR

    Type the appropriate **X** value to set a shift in the X direction
    from the origin and/or the **Y** value to set a shift in the Y
    direction from the origin.

13. Click **OK**.

    The **Settings** dialog box is dismissed, and the **Print Layout
    Window** dialog box reappears.

14. After you have set all the parameters on the **Print Layout Window**
    dialog box, click **OK**.

    If you are printing to a printer or plotter, the selected layout
    sheet(s) is printed and the command is exited.

    OR

    If you optionally selected **Print Area** in Step 5, a set of
    crosshairs appears and you are prompted to identify the area in the
    layout sheet that you want to print.

15. Identify the print area with a rectangle to display the **[Print
    Area](print_area_dialog_box.htm "Print Area Dialog Box"){#h132171
    .jumptemplate target="_self"}** dialog box.

16. Type the appropriate print magnification.

17. Select the **Center** check box to position the center of the print
    area to the center of the printer paper.  Otherwise, the paper is
    positioned according to the **X**,**Y** settings, whose default is
    0,0 (the upper left is the default origin).

    OR

    Type the appropriates **X** value to set a shift in the X direction
    from the origin and/or the **Y** value to set a shift in the Y
    direction from the origin.

18. *Optional:* Click **XY Range** to clear the previously defined print
    area; then specify a new area to print by placing two data points.

19. Click **OK**.

    If you are printing to a printer or plotter, the selected layout
    window is printed and the command is exited.

Printing to file provides a method for generating soft-copy files that
can be stored on disk and printed or plotted as necessary without having
to be in the application to resubmit the plots.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Working with Layout Sheets and                                       |
| Templates](132140.htm){target="_self"}                                |
|                                                                       |
| [Defining the Layout Window Page                                      |
| Setup](defining_the_layout_window_page_.htm){target="_self"}          |
|                                                                       |
| [Insert New Sheet](insert_new_sheet.htm){target="_self"}              |
|                                                                       |
| [Delete Sheet Command](delete_sheet_command.htm){target="_self"}      |
|                                                                       |
| [Rename Sheet](rename_sheet00000752.htm){target="_self"}              |
|                                                                       |
| [Importing Layout Sheets and                                          |
| Templates](importing_layout_sheets_and_temp.htm){target="_self"}      |
|                                                                       |
| [Exporting Layout Sheets and                                          |
| Templates](exporting_a_layout_template.htm){target="_self"}           |
+-----------------------------------------------------------------------+
