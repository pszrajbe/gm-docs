###### Schema Manager Dialog Box {#t341747 .heading6}

This dialog box displays when you select **Manage Data \> Schemas \>
Schema Manager** within GeoMedia Professional, and displays all of the
major options you need to use this command.

Use this dialog box to:

- Create, edit or save a flat schema to a Schema connection.
- Import the schema from, or export to, an XML file.
- Create a copy of the schema as a new schema or append to an existing
  schema.
- Create the feature classes as per the definition of the schema into
  any GeoMedia read-write connection.

### Dialog Box Options {#dialog-box-options .heading3}

**Schema connection**

This field contains all the read-write connections available in GeoMedia
Professional. The last used connection name is stored in a user
preference, and displays the next time the **Schema Manager** dialog box
is opened.

**Schemas**

Displays all the schemas present in the **Schema Connection**.

**Description**

Displays the schema description of the selected schema in the
**Schemas** list.

**New**

Displays the New Schema dialog box to let you create a new schema.

**Edit**

Displays the **Add/Edit Feature Class Definitions** dialog box to let
you add or edit feature class definitions in the selected schema.  This
button is only enabled when you have selected a schema.

**Remove**

Removes selected schema(s) from the list with a confirmation message.
 This button is only enabled when you have selected one or more schemas.
 The schemas are deleted from the database when you click Save on the
Schema Manager dialog box.

**Append**

Displays the **Append** dialog box to let you select a schema to append
to the selected schema.  This button is only enabled when you have
selected a schema.

**Copy**

Displays the **Copy Schema** dialog box to let you provide a new name
for the copied schema.  This button is only enabled when you have
selected a schema.

**Import XML\...**

Displays the standard GeoMedia Open file browser to let you select a
Schema Manager XML file.  The schema information is retrieved and the
schema name is added to the Schemas list.

**Export XML\...**

Displays the standard GeoMedia Save As file browser to let you save a
selected schema into an XML file.  The schema name is used as the
default XML file name, but you have the option to specify a different
name.  This button is only enabled when you have selected a schema.

**Add/Edit Globals\...**

Displays the **Add/Edit Globals** dialog box to let you define global
named groups, attributes, and geometries.  This button displays when the
**Schema connection** field has a valid connection.

**Define PickList\...**

Displays the **Define PickList** dialog box to let you define or edit
the picklists.  This button displays when the **Schema connection**
field has a valid connection.

**Construct Feature Classes\...**

Displays the **Construct Feature Classes** dialog box to let you select
the target connection and the coordinate system for the selected
schema\'s features classes.  This button is enabled when you select a
schema.

**Save**

Saves the schemas into the schema connection.  A message box displays
after the schemas are saved successfully.

**Save As\...**

Displays the **Save As** dialog box that lets you save the schemas to
another GeoMedia connection.  If you select a connection that has no
schema tables selected, a message box displays asking if the tables
should be created.

**Close**

Closes the **Schema Manager** dialog box and exits out of the **Schema
Manager** command with a prompt to save the schemas if they are not
already saved.
