## Linkage Details Dialog Box {#t131471 .heading2}

This dialog box is accessed through the **Linkage Details** button on
the **[Export to
AutoCAD](exporting_data_to_autocad.htm "Exporting Data to AutoCAD"){#h131469
.jumptemplate target="_self"}** dialog box, and it allows you to specify
the linkage details for writing attribute information to the drawing
file.

### Dialog Box Options {#dialog-box-options .heading3}

**Link path name**

Enter the link path name by typing the name in the text box or by
selecting a name from the drop-down list.  The drop-down list contains
the available link path names from the output drawing file (if it is in
append mode).  If an available link path from the drawing file is
selected, then the environment, catalog, schema, table, and link field
name details are taken from the existing link of the drawing file.

**Environment**

Specify the environment used by the link by selecting it from the
drop-down list.  The environment can either point to a DSN using the
ODBC driver or to an environment set up in AutoCAD that use the drivers
that connect directly to specific database applications.  This text box
is disabled if you have chosen an existing link path from the drawing
file in the **Link path** text box.

**Catalog**

Specify the catalog (database) used by the link.  The catalog name
should always begin with an alphabetic character.  This text box is
disabled if you have chosen an existing link path from the drawing file
in the **Link path** text box.

**Schema**

Specify the schema (owner) used by the link.  Schema names should always
begin with an alphabetic character.  The schema name identifies a subset
of databases or distinguishes one database from another.  This text box
is disabled if you have chosen an existing link path from the drawing
file in the **Link path** text box.

**Table**

Specify the table used by the link. This text box is disabled if you
have chosen an existing link path from the drawing file in the **Link
path name** text box.

**Link field name**

Select a field from the input record set that will be used as the link
key field for writing the linkage information.  The field name will
follow the link path definition in the drawing file, and the
corresponding field value will be used for writing the ASE link
(extended data) attached with every entity.  If you have chosen an
existing link path name from the drawing file in the **Link path name**
text box, this text box is populated with the link field name as
specified in the drawing file, and it is disabled.
