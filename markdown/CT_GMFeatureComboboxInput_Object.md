# GMFeatureComboboxInput Object

### Description

The **GMFeatureComboboxInput** object allows a recordset to be selected
for processing through a reusable custom control. This control is a
combobox that allows a recordset to be selected from existing
connections, feature classes, spatial models, and queries.

Properties for the **GMFeatureComboboxInput** object provide the
following controls:

- Specify the application associated with the object.
- Set display specifications for connections, queries, read-only feature
  classes, geometry types, and whether connection names are prefixed.

Methods for this control store and restore settings on the control. This
control also fires a **Change** event to notify containers of changes to
the output recordset.

### Remarks

**Note on Refresh Behavior**: The **GMFeatureComboboxInput** control
refreshes its contents only when the **Application** property is set or
the **RestoreDefaults** method is called. The control does not
automatically refresh its contents when the values of its *xxxVisible*
properties (such as **QueriesVisible**) are changed. When changing the
value of any of the *xxxVisible* properties programatically, set the
**Application** property again or call the **RestoreDefaults** method to
refresh the control contents. (You might want to call **StoreDefaults**
before calling **RestoreDefaults**, so that you do not lose your current
selection.)
