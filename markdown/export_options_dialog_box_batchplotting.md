### Export Options Dialog Box {#t121256 .heading3}

Select **GeoMedia Desktop 2023 \> Batch Plotting** from **Start** menu.
Define a Select or Compose Batch Plotting file, and then select **File
\> Export** to display the **Browse for Folder** dialog box. After you
select a folder, the **Export Options** dialog box is displayed, which
allows you to select the file type and resolution of the output files
before you export.

![](o310660.png){#f310660 .hgdalloutputslinkedgeomediatemplate
height="277" width="358" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**Export as type**

Allows you to select from the following file formats:

- GeoMedia Layout Sheet (**\*.gls**) -- the default for first time use
- Bitmap (**\*.bmp**)
- JPEG File Interchange Format (**\*.jpg**)
- Tagged Image File Format - TIFF (**\*.tif**)
- Georeferenced TIFF -- GeoTIFF (\*.**tif**)
- JPEG 2000 (**\*.jp2**)
- Portable Network Graphics (**\*.png**)
- TIFF with LZ77 Compression (\*.**tif**)
- GeoTIFF with LZ77 Compression (\*.**tif**)
- Binary TIFF with CCITT Group 4 Compression (\*.**tif**)
- Binary GeoTIFF with CCITT Group 4 Compression (\*.**tif**)

**Resolution**

This option is only enabled when a raster file format (BMP, JPEG, TIF,
GeoTIFF, JPEG 2000, PNG, TIFF with LZ77 compression, GeoTIFF with LZ77
Compression, Binary TIFF with CCITT Group 4 Compression, Binary GeoTIFF
with CCITT Group 4 Compression) has been selected in the **Export as
type** pull-down list. The pull- down list contains the following
resolutions:

72 dpi, 100 dpi, 200 dpi, 300 dpi, and 600 dpi. The default resolution
setting is 300 dpi. It allows key-in of a custom resolution between 72
and 4000 for Binary TIFF/GeoTIFF with CCITT Group 4 Compression, and
between 72 and 800 for other types.

**JPEG Quality Factor**

This option is enabled if the JPEG raster file format is selected in the
**Export as type** list. It allows you to select the compression and
quality level to preserve in the JPEG file.

**Factor**

This option is enabled if the JPEG raster file format is selected in the
**Export as type** pull-down list. The default value is 15.

**Factor** **slider**

This option is only enabled if the JPEG raster file format is selected
in the **Export as type** pull-down list. The default value is 15.

You can either type the value in the **Factor** field or set the
**Slider** bar position. The numeric range of the slider control is from
0 to 200.

**OK**

When you select **OK**, the utility will write each layout sheet to a
separate file in the directory specified in the **Folder** text box
specified on the [Browse for folder dialog
box](export_browse_for_folder_dialog_box.htm "Export Browse for Folder Dialog Box"){#h121252
.jumptemplate target="_self"}. The filename will be based on the sheet
name and GeoWorkspace being printed, and the file extension will be
based on the type of file being exported ("**gls**", "**bmp**",
"**jpg**", "**jp2**", "**png**" or "**tif**").

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Before writing the files to the
specified folder on the disk, the software will determine if the export
will produce filenames that already exist on the disk. If it finds any,
a message is displayed providing you with the option to overwrite
existing files.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When the workflow involves
exporting to GLS files, avoid using **special characters** (such as
commas) in the Named Legends.

**Cancel**

Dismisses the dialog box and returns to the **Batch Plotting** dialog
box.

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
| [Command Line User Interface](command_line_user_interface.htm){target="_self"}        |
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
| [Export Browse for Folder Dialog                                                      |
| Box](export_browse_for_folder_dialog_box.htm){target="_self"}                         |
|                                                                                       |
| [Supporting Topics](121275.htm){target="_self"}                                       |
|                                                                                       |
| [About Hexagon](573725.htm){target="_self"}                                           |
|                                                                                       |
| [Product Documentation Copyright and Terms of Use](759985.htm){target="_self"}        |
+---------------------------------------------------------------------------------------+
