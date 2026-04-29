### Publishing the SmartStore Warehouse {#t121743 .heading3}

You have the choice of publishing the SmartStore warehouse data
interactively from within the **Publish to GeoMedia SmartStore
Warehouse** program, or you can publish it in batch mode by using the
*SmartPub.exe* program from a command line. Publishing data to an
existing SmartStore warehouse will overwrite the existing data.
Periodically publishing data to a SmartStore warehouse does not update
the data in the SmartStore warehouse, but overwrites it completely with
the fresh data.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You cannot publish to a GeoMedia
SmartStore warehouse if there is an open data connection to it. You must
take measures to ensure that you have closed all connections to the
GeoMedia SmartStore warehouse before you attempt to publish to it. This
is of particular importance if you want to do automated publishing in
batch mode.

Publishing Interactively

Follow these steps to publish your data to the SmartStore warehouse
interactively from within the **Publish to GeoMedia SmartStore
Warehouse** program:

1.  If you have not already done so, open a SmartStore Profile file, or
    enter the information necessary to define a SmartStore Profile on
    the **Publish to GeoMedia SmartStore Profile Warehouse** dialog box.
2.  From within the **Publish to GeoMedia SmartStore Warehouse**
    program, select **Publish Now** from the **File** pull- down menu.
3.  When the processing is complete, select **Exit** from the **File**
    pull- down menu to exit the process.

Publishing in Batch Mode

You can publish your data to the SmartStore warehouse in batch mode by
using the *SmartPub.exe* program. To start this program from a Command
Prompt, it is recommended that you use the Microsoft DOS **start**
command. You must execute it from a folder that is not the location of
the *SmartPub.exe*, which is *C:\\Program Files (x86)\\Common
Files\\Intergraph\\GeoMedia\\Program*, by default.

Start SmartPub.exe -p \<SmartStore profile file\> \[-l \<logfile
name\>\]

where the -p \<SmartStore warehouse file\> parameter is the path and
filename for the required input SmartStore profile (*.ssp*) file, and
the *-l \<logfile name\>* parameter is the path and filename of an
optional log file.

+--------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                 |
|                                                                          |
| [Overview of the Publish to GeoMedia SmartStore Warehouse                |
| Utility](121739.htm){target="_self"}                                     |
|                                                                          |
| [Publish to GeoMedia SmartStore Warehouse Dialog                         |
| Box](smartprofpublish_to_geomedia_smartstore_w.htm){target="_self"}      |
|                                                                          |
| [Publish to GeoMedia SmartStore                                          |
| Warehouse](publish_to_geomedia_smartstore_warehouse.htm){target="_self"} |
|                                                                          |
| [SmartStore Profile                                                      |
| Format](smartstore_profile_format.htm){target="_self"}                   |
|                                                                          |
| [Log File Format](log_file_format.htm){target="_self"}                   |
|                                                                          |
| [About Hexagon](573725_12.htm){target="_self"}                           |
|                                                                          |
| [Product Documentation Copyright and Terms of                            |
| Use](759985_11.htm){target="_self"}                                      |
+--------------------------------------------------------------------------+
