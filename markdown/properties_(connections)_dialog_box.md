## Properties (Connections) Dialog {#t131349 .heading2}

Use the **Properties** dialog to edit information for the selected
connection. When opened, the dialog contains the **Connection name** and
**Connection description** text boxes as well as options for enabling
feature caching and advanced feature model. Other fields and options
available vary depending on the connection type (they are the same as
those for each connection type on the **New Warehouse Connection**
dialog). This dialog opens when you click **Properties** button on the
**Connections** dialog.

**Name and description**

The name and description properties may be edited. Changing these values
does not cause a close and reopen of the warehouse connection.

A change in the name of the connection can have consequences for your
GeoMedia configuration, that may require your follow-up attention. This
can occur, for example, when the new connection name is not known in
another location such as a library or an XML configuration file.

**Enable feature caching**

Turn feature caching on or off. When checked, feature caching is
activated for the connection being created. Default is unchecked. Its
associated value is stored with the connection in the GeoWorkspace. When
checked, **Location** is enabled, and **Enable Caching** dialog opens.

**Location -** Specify the path to a folder in which feature cache files
for this connection are to be accessed and created. Enabled only when
feature caching has been enabled for the connection. Default value is
determined by the **Feature Cache Files** preference as set from the
**File Locations** tab of the **Options** dialog.

##### **Enable Caching** {#enable-caching .heading5}

This dialog describes the results of enabling caching and contains the
following buttons:

**Caching Explained -** Open [Feature
Caching](460217.htm "Feature Caching - Explained"){#h792980
.jumptemplate target="_self"} topic.

**Yes -** Check the **Enable Caching** check box.

**No -** Close the **Enable Caching** dialog and returns with the
**Enable caching** check box unchecked.

Unchecking the **Enable Caching** check box displays a message that all
data will be reloaded from the underlying warehouse, and asks you if you
are sure you want to disable caching for the connection. **Yes -**
disables caching. **No -** keeps caching enabled.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
Unchecking the **Enable Caching** check box reloads all data from the
underlying warehouse.

**Enable advanced feature model**

Turns advanced feature model on or off. When checked, advanced feature
model is activated for the connection being created, through use of the
AFM proxy data server. Default is unchecked. Its associated value is
stored with the connection in the GeoWorkspace. When checked, the
**Advanced** tab on the ribbon is activated.

**OK**

Close the **Properties** dialog, remembers the connection status, closes
the connection, makes the necessary changes to the Connection object,
reopens the connection with its original status and if feature caching
is enabled then corresponding cache files will be created or updated.

**Cancel**

Close the **Properties** dialog without making any changes.

![exclamation_point_icon](769380.png){#f769380_1
.embeddedgiffiletemplate height="32" width="32" vspace="0" hspace="0"
align="bottom" border="0"} Once a dataset is converted to AFM, creating
feature classes in non-AFM mode is not supported for connections to
databases that do not support triggers (like Access) or for database
instances that do not have triggers enabled.

If connected in non-AFM mode to a database instance that has AFM
metadata but no AFM database triggers installed, then the AFM portion of
the metadata is not created for feature classes when using Feature Class
Definition command, etc. This can be rectified by running the Feature
Model command and adding feature classes (and attribute classes).
