### Command Line User Interface {#t121249 .heading3}

The command line user interface allows you start the Batch Plotting
Utility, and to print or to export from a Command Prompt window. Both
Select and Compose Batch Plotting files are supported. The syntax for
the command line use interface is as follows:

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}

Changes in INI text variable values are not honored when Index Feature
Cache (IFC) is turned on. This is a known limitation.

### Start {#start .heading3}

To start the Batch Plotting Utility from a Command Prompt, it is
recommended that you use the Microsoft DOS **start** command:

start batchplot.exe

See the Microsoft DOS documentation for complete information on the
**start** command.

### Print {#print .heading3}

The purpose of the **print** command is to print layout sheets in the
Batch Plotting file from the command line. The syntax for the **print**
command is as follows:

BatchPlot print \<options\> \<gbp file\>

Options available:

**-- printer \<device name\>** - indicates printer or plotter --
**required** option.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When printing to a remote device,
the syntax for \<device name\> is defined as \"\\\\Node Name\\Printer
Name.\" When printing to a local device, the syntax for \<device name\>
is defined as \"Printer Name.\" The Node Name should not be included
when submitting print jobs to a local device.

**-- num \<integer value\>** - number of copies -- **optional** --
default is 1.

**-- collate** -- indicates output should be collated -- **optional** --
default is to not collate.

**-- file \"\<drive:\\directory\>\"** **optional** -- indicates print to
file and identifies the location where printer files will be output.
Double quotes are required if \"**directory**" contains spaces. The
software will automatically use the sheet name as the file root name --
default is not to print to file.

**-- magnification \<real number\>** -- **optional** -- default is 100.
This is the print magnification value specified on the **Settings**
dialog box.

##### Example command line: {#example-command-line .heading5}

BatchPlot print --printer \\\\PRINTSERVER\\HP3500CP
C:\\Temp\\MySample.gbp

BatchPlot print --printer \"Adobe PDF\" --file \"C:\\Temp\\My
Directory\" \"C:\\Temp\\My Sample.gbp\"

### Export {#export .heading3}

The purpose of the **export** command is to provide the option of
exporting the layout sheets to an external disk file. The syntax for the
**export** command is as follows:

BatchPlot export \<options\> \<gbp file\>

Options available:

**-- file \"\<drive:\\directory\>\"**  -- **required** option --
indicates the location where files will be output. Double quotes are
required if \"directory\" contains spaces. The software will
automatically use the sheet name as the file root name**.**\
**-- type**  **\<gls or bmp or jpg or tif or geotiff or jp2 or LZ77Tiff
or LZ77geotiff or TIFFG4 or GTIFG4\>** -- indicates file type - the
default is \"gls\".\
**-- resolution \<between 72 and 4000 for Binary TIFF/GeoTIFF with CCITT
Group 4 Compression, and between 72 and 800 for other types\>** --
default is 300 -- resolution is required for all file formats **except**
\"gls\".\
**- qfactor \<0 to 200\>** --default is 15 -- qfactor is required for
\"jpg\" file format.

##### Example command line: {#example-command-line-1 .heading5}

BatchPlot export -file \"C:\\Temp\\My Directory\" C:\\Temp\\MySample.gbp

BatchPlot export -file \"C:\\Temp\\My Directory\" --type jpg
--resolution 200 --qfactor 15 \"C:\\temp\\Sample File.gbp\"

+---------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                              |
|                                                                                       |
| [Overview of the Batch Plotting                                                       |
| Utility](overview_of_batch_plotting.htm){target="_self"}                              |
|                                                                                       |
| [Technical Summary](technical_summary.htm){target="_self"}                            |
|                                                                                       |
| [Attribute SmartFrame Groups in Layout                                                |
| Templates](attributing_smartframe_groups_in_layout_templates.htm){target="_self"}     |
|                                                                                       |
| [Create a New Select Batch Plotting                                                   |
| File](create_a_new_select_batch_plotting_file.htm){target="_self"}                    |
|                                                                                       |
| [Create a New Compose Batch Plotting                                                  |
| File](create_a_new_compose_batch_plotting_file.htm){target="_self"}                   |
|                                                                                       |
| [Create New Layout Sheets that Follow a Linear                                        |
| Network](creating_new_layout_sheets_that_follow_a_linear_network.htm){target="_self"} |
|                                                                                       |
| [Load an Existing Batch Plotting                                                      |
| File](load_an_existing_batch_plotting_file.htm){target="_self"}                       |
|                                                                                       |
| [Modify an Existing Batch Plotting                                                    |
| File](modify_an_existing_batch_plotting_file.htm){target="_self"}                     |
|                                                                                       |
| [Export Batch Plotting Files to Disk                                                  |
| Files](export_batch_plotting_files_to_disk_files.htm){target="_self"}                 |
|                                                                                       |
| [Print a Batch Plotting File](print_a_batch_plotting_file.htm){target="_self"}        |
|                                                                                       |
| [Variable Text String                                                                 |
| Substitution](variable_text_string_substitution.htm){target="_self"}                  |
|                                                                                       |
| [GeoMedia Batch Plotting (.gbp) File Format - XML                                     |
| Schema](geomedia_batch_plotting_(.gbp)_file_format_-_xml_schema.htm){target="_self"}  |
|                                                                                       |
| [Sheet Selection Dialog Box](sheet_selection_dialog_box.htm){target="_self"}          |
|                                                                                       |
| [Sheet Composition Dialog Box](sheet_composition_dialog_box.htm){target="_self"}      |
|                                                                                       |
| [Sheet Composition Dialog Box - General                                               |
| Tab](sheet_composition_dialog_box_-_general_tab.htm){target="_self"}                  |
|                                                                                       |
| [Sheet Composition Dialog - Base Map                                                  |
| Tab](sheet_composition_dialog_box_-_base_map_tab.htm){target="_self"}                 |
|                                                                                       |
| [Sheet Composition Dialog Box - Overview Map                                          |
| Tab](sheet_composition_dialog_box_-_overview_map_tab.htm){target="_self"}             |
|                                                                                       |
| [Sheet Composition Dialog Box - Locator Index Map                                     |
| Tab](sheet_composition_dialog_box_-_locator_index_map_tab.htm){target="_self"}        |
|                                                                                       |
| [Sheet Composition Dialog Box - Adjoining Index Map                                   |
| Tab](sheet_composition_dialog_box_-_adjoining_index_map_tab.htm){target="_self"}      |
|                                                                                       |
| [Group Properties Dialog Box](group_properties_dialog_box.htm){target="_self"}        |
|                                                                                       |
| [Print Dialog Box](print_dialog_box.htm){target="_self"}                              |
|                                                                                       |
| [Settings Dialog Box](settings_dialog_box_batchplotting.htm){target="_self"}          |
|                                                                                       |
| [Export Options Dialog                                                                |
| Box](export_options_dialog_box_batchplotting.htm){target="_self"}                     |
|                                                                                       |
| [Export Browse for Folder Dialog                                                      |
| Box](export_browse_for_folder_dialog_box.htm){target="_self"}                         |
|                                                                                       |
| [Supporting Topics](121275.htm){target="_self"}                                       |
|                                                                                       |
| [About Hexagon](573725.htm){target="_self"}                                           |
|                                                                                       |
| [Product Documentation Copyright and Terms of Use](759985.htm){target="_self"}        |
+---------------------------------------------------------------------------------------+
