# GMDropDownTreeviewDotNet Control

### Description

The **GMDropDownTreeviewDotNet** control is a .NET replacement for the
**GMDropDownTreeView** control, and provides similar functionality to
this control. It does not populate the feature data by extracting
information from the GeoMedia **Document** object. Thus, it does not
support data-specific properties like **ConnectionsVisible**,
**QueriesVisible** and so forth, nor does it bind to GeoMedia
**Application** or **Document** objects. This control behaves more like
a generic .NET treeview control, so it provides more flexibility and
increases the scope of its usage.

The **GMDropDownTreeviewDotNet** control is populated by the
**FeatureTreeviewServiceDotNet** in most use cases.

The **GMDropDownTreeviewDotNet** control provides the following
functionality:

- Provides a treeview in a drop-down window.
- The treeview is exposed as a property so that the client is able to
  manage its contents and navigate.
- Provides properties, methods, and events to enable the client to
  populate the treeview and gather the user\'s selection.

Some properties of the **GMDropDownTreeView** control are not available
in **GMDropDownTreeviewDotNet** because the functionality was inherited
from the combo box. See the tables below for a comparison.

  --------------------------------- -------------------------------------------
  **GMDropDownTreeView Property**   **GMDropDownTreeViewDotNet Property**
  DisplayFullName                   DisplayFullName
  MaximumDropDownHeight             DropDownHeight (inherited from combo box)
  Locked                            Enabled (inherited from combo box)
  TreeView                          TreeView
  SelectedNode                      SelectedNode
  TargetImageIndexes                TargetImageIndexes
  SelectedItem                      SelectedItem
  --------------------------------- -------------------------------------------

  ------------------------------- -------------------------------------
  **GMDropDownTreeView Method**   **GMDropDownTreeViewDotNet Method**
  ClearSelectedItem               ClearSelectedItem
  ------------------------------- -------------------------------------

  ------------------------------ -------------------------------------
  **GMDropDownTreeView Event**   **GMDropDownTreeViewDotNet Event**
  ItemSelected                   ItemSelected
  DropDown                       DropDown (inherited from combo box)
  ------------------------------ -------------------------------------
