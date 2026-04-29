### Finding an Address {#t131916 .heading3}

**Find Address** lets you find the location of an input address and to
display it as a point in a map window.  This command performs address
matching of an address that has a defined transformation between the
source (user input) and target (geocoding engine) address formats.

Specifying the input for this command is a two-step process in which you
first define parameters on the **Find Address Options** dialog box.  You
then provide additional address details and perform the actual find
through the **Find Address** dialog box.  The **Find Address** dialog
box is displayed only if the geocoding folder has first been defined.
 If you try to start this command and no geocoding directory is known to
the command (or a previously specified one does not exist), the **Find
Address Options** dialog box is displayed first to let you define the
geocoding directory. (Clicking **Options** on the **Find Address**
dialog box also displays the **Find Address Options** dialog box.)

1.  Select **Analysis \> Utilities \> Find Address** (GeoMedia Desktop)
    or **Home \> Locations \> Find Address \> Find Address** (GeoMedia
    Viewer).

2.  On the **[Find Address
    Options](find_address_options_dialog_box.htm "Find Address Options Dialog Box"){#h131917
    .jumptemplate target="_self"}** dialog box, enter the **Geocoding
    directory**.  You can use **Browse** to locate the directory.

    The first time you run this command, the **Find Address Options**
    dialog box should be displayed.  If not, click **Options** on the
    **Find Address** dialog box to display it.

3.  From the **Geocoding dataset** drop-down list, select the data set
    name.  If **\<By address element\>** has been chosen from the
    **Geocoding dataset** drop-down list, go to Step 3; then select the
    address element name for data set selection.  Otherwise, go to Step
    5.

4.  Select the address element to be used to specify the name of the
    geocoding data set to be used.

5.  Select the **Input address format** from the drop-down list.

6.  Type a value in the **Minimum match score** text box that will
    determine if an address has been successfully matched.  The default
    value is 100.

7.  Type the **Offset distance** or accept the default value.

8.  Select the unit of measure from the **Units** drop-down list.  The
    default selection is meters.

9.  Type the **Squeeze factor**.

10. Type the **Maximum number of candidates**.

11. *Optional:* Click the **Style** button to open the **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box and to change the display
    style of the geocoded address point geometry results.

12. Click **OK** to continue to the **[Find
    Address](find_address_dialog_box.htm "Find Address Dialog Box"){#h131920
    .jumptemplate target="_self"}** dialog box.

13. Under the **Value** column of the grid, specify the values for each
    of the corresponding address elements.

14. *Optional:*  Click **Options** to go to the **Find Address Options**
    dialog box and to specify or change the parameters used in the
    address geocoding process.

15. After all the parameters are defined, click **Find** to start the
    **Find Address** geocoding operation.

    If an address match is returned, the map window is centered at the
    current scale on the point geometry that is the location of the
    returned address match.  The match status details are populated in
    the **Match results** field.

    For more information on the list of candidates, click **Details** to
    open the **[Find Address
    Details](218967.htm "Find Address Details Dialog Box"){#h218968
    .jumptemplate target="_self"}** dialog box.

16. You can review the match results and exit the dialog box, or you can
    run other searches by clicking **Options** and changing the input
    parameters on the **Find Address Options** dialog box.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Geocoding](131915.htm){target="_self"}                               |
|                                                                       |
| [Geocoding Multiple                                                   |
| Addresses](geocoding_multiple_addresses.htm){target="_self"}          |
|                                                                       |
| [Intersection Geocoding](intersection_geocoding.htm){target="_self"}  |
+-----------------------------------------------------------------------+
