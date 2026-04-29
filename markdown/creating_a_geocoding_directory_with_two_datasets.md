### Creating a Geocoding Directory with Two Datasets {#t143906 .heading3}

In this workflow, you use a geocoding model file to add a second
geocoding dataset, and then you append this second dataset to your
geocoding directory file.

1.  Select **GeoMedia Desktop 2023 \> Publish Address Geocoding Index**
    from **Start** menu.
2.  Click **Browse** to locate the appropriate location and .*xml* file.
     
3.  Select the filename; then click **Next**.
4.  On the second wizard page, click **New Connection**, select the
    connection type, and then click **Browse**.
5.  Select the appropriate .*mdb* file for the warehouse; then click
    **OK**. 
6.  From the feature class selection field, select the feature class,
    check the appropriate check box(es), and then click **Next**.
7.  On the wizard page, select the appropriate **Address definition**.  
8.  Note that this time, you do not have to select any of the address
    element attributes as all are now predefined; then click **Next**.
9.  Review the address range definitions and notice that the To/From
    Left/Right fields are all already populated with the address range
    attributes from your warehouse feature class.  No changes are needed
    as all are predefined.  Click **Next**.
10. The Matching Index wizard page is displayed.  Accept the default
    index; then click **Next**.
11. On the output AGI filename wizard page, change the output filename
    from the default of the warehouse name to another .*agi* filename;
    then click **Next**.
12. The next page of the wizard creates the optional **Geocoding
    Directory file**.  This file will contain references to the dataset
    and AGI file.  Check the **Add to geocoding directory** check box to
    create the directory file.  
13. Select the appropriate .*xml* filename from the recent file
    drop-down list for the directory filename (if the file already
    exists, the command appends the file); then specify the dataset name
    and an optional description type.      
14. Click **Next**; then review the summary page for the correct input
    and output information.
15. Finally, click **Finish**.
16. When the AGI building process is complete, note at the bottom of the
    process log page that the geocoding directory file has been updated,
    not created.

+-------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                      |
|                                                                               |
| [Overview of the Publish Address Geocoding Index File                         |
| Utility](overview_publish_address_geocoding_index_file.htm){target="_self"}   |
|                                                                               |
| [Building an Address Geocoding Index                                          |
| File](building_an_address_geocoding_index_file.htm){target="_self"}           |
|                                                                               |
| [Overview](overview_geocoding.htm){target="_self"}                            |
|                                                                               |
| [Input](input.htm){target="_self"}                                            |
|                                                                               |
| [Output](output.htm){target="_self"}                                          |
|                                                                               |
| [Using the Publish Address Geocoding Index                                    |
| Wizard](using_the_publish_address_geocoding_index_wizard.htm){target="_self"} |
|                                                                               |
| [Command-line Parameters](436573.htm){target="_self"}                         |
|                                                                               |
| [About Hexagon](573725_11.htm){target="_self"}                                |
|                                                                               |
| [Product Documentation Copyright and Terms of                                 |
| Use](759985_10.htm){target="_self"}                                           |
+-------------------------------------------------------------------------------+
