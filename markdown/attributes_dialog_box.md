## Attributes Dialog Box {#t131480 .heading2}

Select **Attributes** on the **[Export to Design
File](export_to_design_file_dialog_box.htm "Export to Design File Dialog Box"){#h131473
.jumptemplate target="_self"}** to open this dialog box, which allows
you to set attribute linkage information.

### Dialog Box Options {#dialog-box-options .heading3}

**Add Linkage**\
 \
Select to specify that attributes linkages of the feature class or query
selected for export will be also exported.\
 \
**Linkage properties**

**Entity number**

Enter the entity number of the table to which you want to link the
output design file elements. The entity number in the attribute linkage
corresponds to the table in the database that the element is linked to.
Any numeric value between 0 and 65535 is accepted.

**Linkage type**

Select a linkage type from the drop-down list. A variety of different
linkage formats are supported. Select a format that is supported by your
MicroStation application. The default linkage type is Oracle.

**Occurrence number**

Select an occurrence number from a list of available attributes.  For
each feature being exported, the value of this occurrence number field
is used as the occurrence number in that element\'s linkage information.
 You may also specify any numeric value as the occurrence number.
