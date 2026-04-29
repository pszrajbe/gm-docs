##### Attaching an External Data Source {#t131560 .heading5}

The procedure for attaching an external data source varies somewhat,
depending on whether your external data-source information is from a
text file, Excel worksheet, or Xbase (dBASE or Paradox) database.\
 \
![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can only attach an external
data source to a read-write Access warehouse connection.\
 

Attaching a Text File Data Source

1.  Select ****Manage Data \> Feature Data \> Features**** to open the
    **[Feature Class
    Definition](feature_class_definition_dialog_.htm "Feature Class Definition Dialog Box"){#h131539
    .jumptemplate target="_self"}** dialog box.
2.  On the ****Feature classes**** drop-down list, double click the
    appropriate read-write
    [warehouse](javascript:toggleInline('130799') "warehouse"){#h130799
    .expandinginlinetemplate target="_self"}[ Source of geographic data
    for the software.]{#d130799 .expandinginline style="display:none"}
    [connection](javascript:toggleInline('130801') "connection"){#h130801
    .expandinginlinetemplate target="_self"}[ The link between a
    GeoWorkspace and a warehouse.]{#d130801 .expandinginline
    style="display:none"}.
3.  Click ****Attach****.
4.  Select ****Text**** from the ****Type**** drop-down list.
5.  Type the full path/filename of the text file for the source in the
    ****Source**** field, or select ****Browse**** to locate the file.
    You must specify a valid filename with read access.
6.  *Optional:* Change the default ****Target table**** name.
7.  Click ****OK**** to create the new table and to attach it to the
    external text file.

###  {#section .heading3}

Attaching an Excel Data Source

1.  Select ****Manage Data \> Feature Data \> Features**** to open the
    **[Feature Class
    Definition](feature_class_definition_dialog_.htm "Feature Class Definition Dialog Box"){#h131539_2
    .jumptemplate target="_self"}** dialog box.
2.  On the ****Feature classes**** drop-down list, double click the
    appropriate read-write
    [warehouse](javascript:toggleInline('130799_2') "warehouse"){#h130799_2
    .expandinginlinetemplate target="_self"}[ Source of geographic data
    for the software.]{#d130799_2 .expandinginline style="display:none"}
    [connection](javascript:toggleInline('130801_2') "connection"){#h130801_2
    .expandinginlinetemplate target="_self"}[ The link between a
    GeoWorkspace and a warehouse.]{#d130801_2 .expandinginline
    style="display:none"}.
3.  Click ****Attach****.
4.  Select ****Excel 1.0**** (where **1.0** is the Excel version used to
    create the workbook) from the **Type** drop-down list.
5.  Type the full path/filename of the Excel file for the source in the
    ****Source**** field, or select ****Browse**** to locate the file.
    You must specify a valid filename with read access.
6.  *Optional:* In the ****Tables to attach**** selection area, select
    one or more worksheets to attach (some versions of Excel do not
    support multiple worksheets).
7.  *Optional:* Change any of the default ****Target table**** names.
8.  Click ****OK**** to create the new table(s) and to attach it to the
    external Excel worksheet(s).

###  {#section-1 .heading3}

Attaching an Xbase Database Data Source

1.  Select ****Manage Data \> Feature Data \> Features**** to open the
    **[Feature Class
    Definition](feature_class_definition_dialog_.htm "Feature Class Definition Dialog Box"){#h131539_3
    .jumptemplate target="_self"}** dialog box.
2.  On the ****Feature classes**** drop-down list, double click the
    appropriate read-write
    [warehouse](javascript:toggleInline('130799_3') "warehouse"){#h130799_3
    .expandinginlinetemplate target="_self"}[ Source of geographic data
    for the software.]{#d130799_3 .expandinginline style="display:none"}
    [connection](javascript:toggleInline('130801_3') "connection"){#h130801_3
    .expandinginlinetemplate target="_self"}[ The link between a
    GeoWorkspace and a warehouse.]{#d130801_3 .expandinginline
    style="display:none"}.
3.  Click ****Attach****.
4.  Select one of the Xbase data source types (****dBASE**** or
    ****Paradox****) from the ****Type**** drop-down list, verifying
    that the version of type corresponds with the version of the data
    source.
5.  Type the full path of the folder where the source tables are located
    in the ****Source**** field, or select ****Browse**** to locate the
    folder. You must specify a valid folder with read access.
6.  Select one or more tables to attach.
7.  Click ****OK**** to create the new table(s) and to attach it to the
    external Xbase table(s).

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Using the ODBC Tabular data server is an alternative to using the
  ****Attach**** table command.
- The dBase file must use 8.3 filename conventions.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Attaching an External Data Source](131559.htm){target="_self"}       |
|                                                                       |
| [Editing an Attached                                                  |
| Table](editing_an_attached_table.htm){target="_self"}                 |
|                                                                       |
| [Reviewing an Attached                                                |
| Table](reviewing_an_attached_table.htm){target="_self"}               |
|                                                                       |
| [Copying an Attached                                                  |
| Table](copying_an_attached_table.htm){target="_self"}                 |
|                                                                       |
| [Detaching an Attached                                                |
| Table](detaching_an_attached_table.htm){target="_self"}               |
+-----------------------------------------------------------------------+
