# GMDropDownTreeview/GMDropDownTreeviewDotNet

The **GMDropDownTreeview** control looks similar to a combo box and
provides a treeview in the drop-down.

**Typelib:**    **ProgID:** GeoMedia.GMDropDownTreeview

+-------------------------------------------+--------------------+--------+
| [Properties:]{style="font-weight: bold;"} |                    |        |
+-------------------------------------------+--------------------+--------+
| DisplayFullName                           | Boolean            | r/w    |
+-------------------------------------------+--------------------+--------+
| Locked                                    | Boolean            | r/w    |
+-------------------------------------------+--------------------+--------+
| MaximumDropDownHeight                     | Integer            | r/w    |
+-------------------------------------------+--------------------+--------+
| SelectedItem                              | String             | r/w    |
+-------------------------------------------+--------------------+--------+
| SelectedNode                              | Object             | r/w    |
+-------------------------------------------+--------------------+--------+
| TargetImageIndexes                        | Variant            | r/w    |
|                                           | (integer/array of  |        |
|                                           | integers)          |        |
+-------------------------------------------+--------------------+--------+
| Treeview                                  | Object             | r      |
+-------------------------------------------+--------------------+--------+

 

+----------------------------------------+---+
| [Methods:]{style="font-weight: bold;"} |   |
+----------------------------------------+---+
| ClearSelectedItem                      |   |
+----------------------------------------+---+

 

  --------------------------------------------------------------------- -----------------------
  [Events]{style="font-weight: bold;"}[:]{style="font-weight: bold;"}    
  DropDown                                                               
  ItemSelected                                                          \[in\] Object SelNode
  --------------------------------------------------------------------- -----------------------

The [GMDropDownTreeviewDotNet]{style="font-weight: bold;"} control is a
.NET replacement for the
[GMDropDownTreeView]{style="font-weight: bold;"} control, and provides
similar functionality to this control.

**Typelib:**  N/A  **Namespace:** Intergraph.GeoMedia.Controls

+-------------------------------------------+--------------------+--------+
| [Properties:]{style="font-weight: bold;"} |                    |        |
+-------------------------------------------+--------------------+--------+
| DisplayFullName                           | Boolean            | r/w    |
+-------------------------------------------+--------------------+--------+
| SelectedItem                              | String             | r/w    |
+-------------------------------------------+--------------------+--------+
| SelectedNode                              | TreeNode           | r/w    |
+-------------------------------------------+--------------------+--------+
| TargetImageIndexes                        | Object             | r/w    |
|                                           | (integer/array of  |        |
|                                           | integers)          |        |
+-------------------------------------------+--------------------+--------+
| Treeview                                  | Treeview           | r      |
+-------------------------------------------+--------------------+--------+

 

+----------------------------------------+---+
| [Methods:]{style="font-weight: bold;"} |   |
+----------------------------------------+---+
| ClearSelectedItem                      |   |
+----------------------------------------+---+

 

+---------------------------------------------------------------------+----------------------------------------------------+
| [Events]{style="font-weight: bold;"}[:]{style="font-weight: bold;"} |                                                    |
+---------------------------------------------------------------------+----------------------------------------------------+
| ItemSelected                                                        | \[in\] Object sender,\                             |
|                                                                     | \[in\]                                             |
|                                                                     | Intergraph.GeoMedia.Controls.ItemSelectedEventArgs |
|                                                                     | e                                                  |
+---------------------------------------------------------------------+----------------------------------------------------+
