## Add WMS Legend Entry Dialog Box {#t253700 .heading2}

The **Add WMS Legend Entry** dialog box lets you display the WMS layers
in a hierarchical manner .  This resizable dialog box is accessed from
the **Legend \> Add WMS Legend Entry** menu item.

### Dialog Box Options {#dialog-box-options .heading3}

**Connection**

Click to open a pull-down list from which you can select the appropriate
WMS connection from a list of all WMS connections present in the
GeoWorkspace. By default, the name of the first WMS connection is
displayed.

**WMS Layers**

Displays a check box-enabled treeview of the WMS layers for the selected
WMS connection honoring the hierarchy. By default, the check boxes of
all the listed layers are unchecked. If a group layer is checked or
unchecked, all the sublayers listed under it are also checked or
unchecked. You can reorder the layers within a group or subgroup by
using drag-and-drop. When you check a layer, the **Legend entry title**
text box is enabled.

Right clicking on a layer name displays right click menu from which you
can select **Show Capabilities** to display the **Capabilities of**
\<Layer name\> dialog box. This dialog box display the capabilities of
the layer that includes, name, title, abstract, online resources URL,
queryable, and time request supported. If time dimension request is
supported, attribute values of time dimension and the supported values
are also shown.

**Available styles for the selected layer**

Click to open a pull-down list from which you can select the appropriate
style from a list of all the styles supported by the layer selected in
the **WMS Layers** treeview. If no style is selected, the default style
of the layer is used. If you specify an SLD URL, the style(s)
corresponding to the highlighted layer from the SLD are also populated
in the list. You can optionally select one of the listed styles. If you
select a style for a layer, it is shown selected whenever you click on
this layer again. By default, this control is enabled and empty.

**Legend entry title**

Accept the default title (WMS Layers of \<ConnectionName\>\<auto
increment number\>), or type a title for the new legend entry. The title
is used for the legend entry title created on the **Display Order** and
**Groups** tabs of the legend view control. This text box is enabled
when any layer in the WMS Layers treeview is checked.

**Include time parameter**

Check this check box to select a date/time to be used in the GetMap
request from the pull-down list. If checked, it enables the **Use this
date** and **Use current** options.

**Use this date**

If this option is selected, it enables the date/time pull-down list.

*Date/Time pull-down list*

This lets the user to select a date/time value to be used in the GetMap
request. The Date/Time input in this control is assumed to be in the
current time zone supported by the WMS service.

**Use current**

If this option is selected, *current* is passed in the GetMap request.

**Styled Layout Descriptor (SDL)**

Check this check box to use SLD styles instead of the default basic
styles. Checking enables the **SLD URL** text box for entry of the
appropriate URL. Whenever you uncheck this check box, any styles added
from the SLD document for a layer are removed. This check box is enabled
only if the WMS Service supports SLD. By default, the check box is
unchecked.

**SLD URL**

Type a valid SLD URL to be treated as a style library. The command lets
you specify named or user-defined styles from the SLD to be associated
with the layers selected for creating the output legend entry. To enable
the SLD style(s), the SLD URL should be specified before selecting a WMS
layer(s).

The specified URL populates the **Available styles for the selected
layer** pull-down list with the styles from the SLD for the selected
layer in addition to the named styles as advertised in the Capabilities
response. If you type a new URL in the **SLD URL** text box, styles from
the previous SLD document from every layer are removed, and styles from
currently specified SLD document are added to every layer. By default,
this text box is disabled.
