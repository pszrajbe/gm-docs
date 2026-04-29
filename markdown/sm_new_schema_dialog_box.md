###### New Schema Dialog Box {#t341746 .heading6}

This dialog box displays when you click **New** on the **Schema
Manager** dialog box, and lets you accept the default schema name
provided or define a schema name.

Use this dialog box to create a blank schema or build a schema from an
existing GeoMedia connection.

### Dialog Box Options {#dialog-box-options .heading3}

**Name**

Displays the name for the new schema.  The default name is **Schema**
with the next available number appended to provide a unique name.  You
can provide a new name.  If you type an existing schema name a message
box displays asking you to provide a unique schema name.

**Description**

Optional.  Lets you type a description of the schema.

**Start with**

Contains options to create a blank schema or to build a schema from an
existing GeoMedia connection.

**Blank schema**

Lets you create a blank schema with no feature class definitions.  This
is the default selection.

**GeoMedia connection**

Lets you build a schema from an existing GeoMedia warehouse.  The list
of open connections displays in the drop-down list below the field name.
 This list is only enabled when you select the **GeoMedia connection**
radio button.  The first available connection is the default selection.

**OK**

Dismisses the dialog box and creates the new schema.  The new schema is
added to the **Schemas** list on the **Schema Manager** dialog box.  If
you selected a connection with a schema containing picklist information,
only the value and description pairs of the picklists are stored into
memory.  The picklist table name, value field name, description field
name, and the filter clause information are not stored.  You can define
this information again through the **Set PickList** dialog box.

**Cancel**

Dismisses the dialog box without creating the new schema.
