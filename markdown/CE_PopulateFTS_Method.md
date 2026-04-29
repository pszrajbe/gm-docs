# Populate Method

### Description

The **Populate** method populates either the standard treeview or the
**GMDropDownTreeview** control.

### Syntax

object.**Populate(*oControl*)**

### Elements

**object**

Required. The **FeatureTreeviewService** object.

**oControl**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: See Remarks.

### Remarks

The treeview passed into the service (either directly or associated with
**GMDropDownTreeview**) should have a standard Microsoft *ImageList*
control associated with it. The **Application** object must be set
before calling this method. If other properties are not set before
calling this method, their default values are used.

This method populates the treeview from the properties specified. Empty
nodes are displayed as per the **ItemsVisible** property bit mask.

If the treeview passed to the method is not empty, it is cleared and
re-populated with current data available from the **Application**. If
the ImageList associated with the treeview is not empty, it is emptied
and reloaded with bitmaps.

Ordering of the contents of the treeview:

Various items of different types are added to the treeview in a fixed
order.

If the categories bit is set in the **ItemsVisible** property, the
\"Categories\" node appears at the top (at the first level). Under it,
categories are defined at the second level. Under them, sub-categories
or features reside at deeper levels. If *gmcfCategoriesHideQuery* is set
on the **ContentFilter** property, then query items are not be shown
under any of the categories. If *gmcfCategoriesHideEmptyCategories* is
set on the **ContentFilter**, empty categories are not added to the
tree. If no categories have been defined, an empty (non-expandable)
\"Categories\" node is still shown. If the categories bit is not set in
**ItemsVisible** property, the Categories node and its child nodes are
not shown.

If any source warehouse connection of any of the categorized feature
classes is closed or invalid, it is shown with a special bitmap (whose
representative enum value is *gmtvimgQueryClosed*), indicating that the
feature class is not accessible. Categorized queries are not validated.
Categorized query nodes are populated with a regular query bitmap,
regardless of whether they are valid or invalid or from a closed
connection.

If the queries bit is set in the **ItemsVisible** property, the
\"Attached Data\" and \"Queries\" Nodes are added to the treeview, and
it follows the \"Categories\" Node (if present) at the first level. If
categories node is absent, it is the top-most node at the first level.
If no queries exist, empty (non-expandable) \"Attached Data\" and
\"Queries\" nodes are still added. If the queries bit is not set in the
**ItemsVisible** property, the \"Attached Data\" and \"Queries\" nodes
are not shown.

If the spatial models bit is set in the **ItemsVisible** property, the
\"Spatial Models\" node is added to the treeview, and it is the third on
the first level of the tree (after the \"Queries\" node). The actual
sequence in the tree depends on the presence/absence of the
\"Categories\" and \"Queries\" nodes. If the spatial models bit is not
set in the **ItemsVisible** property, the \"Spatial Models\" node is not
shown.

If the reference features bit is set in the **ItemsVisible** property,
the \"Reference Features\" node is added to the treeview, and it is the
fourth on the first level of the tree (after the \"Spatial Models\"
node). The actual sequence on the tree depends on the presence/absence
of the \"Categories\", \"Queries\" and \"Spatial Models\" nodes. Under
the \"Reference Features\" node, there is a list of only those warehouse
connections that contain the feature classes that are designated as
reference features. These warehouse connection nodes in turn have nodes
representing reference feature classes. If no features have been
designated as reference features, an empty reference features top-level
node is displayed. If the source warehouse connection(s) of the
reference features are closed, they (along with their designated
reference features) are not shown.

If the select set bit is set in the **ItemsVisible** property, the
\"SelectSet\" node is added to the treeview, and it follows the
\"Categories,\" \"Queries\", \"Spatial Models\", and \"Reference
Features\" nodes (if present) at the first level. If these nodes are
absent, it is the topmost node at the first level. If nothing exists in
the select set, an empty (non-expandable) \"Select Set\" node is added.
If the SelectSet bit is not set, a\"Select Set\" node is not added to
the treeview.

If the connections bit is set in **ItemsVisible** property, all the open
warehouse connections are shown alphabetically ordered in ascending
order (Subject to the **ReadOnlyVisible** property). They are all
present at the first level and follow the \"Categories,\" \"Queries,\"
\"Reference Features\", \"Spatial Models\", and \"Select Set\" nodes, if
present. If the connections bit is not set, no warehouse connection
nodes are added to the treeview.

In case of an error, this method raises an exception.

*ImageList* is populated with following images at specified indexes. The
index values are available as constants for easily determining the node
type.

  ------------------------------------------------------- -------------------------------- ----------------- -----------------------
  **Image**                                               **Description**                  **Index value**   **Enum value**
  ![](img_1.gif){vspace="0" hspace="0" border="0"}        Default / Unknown                1                 gmtvimgDefault
  ![](img_2.gif){vspace="0" hspace="0" border="0"}        Category root / branch           2                 gmtvimgCategory
  ![](img_3.gif){vspace="0" hspace="0" border="0"}        Connection rool                  3                 gmtvimgConnection
  ![](img_4.gif){vspace="0" hspace="0" border="0"}        Area features                    4                 gmtvimgArea
  ![](img_5.gif){vspace="0" hspace="0" border="0"}        Compound features                5                 gmtvimgSpatialAny
  ![](img_6.gif){vspace="0" hspace="0" border="0"}        Imagefeatures                    6                 gmtvimgCoverage
  ![](img_7.gif){vspace="0" hspace="0" border="0"}        Graphic text features            7                 gmtvimgGraphicText
  ![](img_8.gif){vspace="0" hspace="0" border="0"}        Linear features                  8                 gmtvimgLine
  ![](img_9.gif){vspace="0" hspace="0" border="0"}        Nongraphic features              9                 gmtvimgNonGraphic
  ![](img_10.gif){vspace="0" hspace="0" border="0"}       Point features                   10                gmtvimgPoint
  ![](img_11.gif){vspace="0" hspace="0" border="0"}       Query result features            11                gmtvimgQuery
  ![](img_12.gif){vspace="0" hspace="0" border="0"}       Queries root                     12                gmtvimgQueries
  ![](img_13.gif){vspace="0" hspace="0" border="0"}       Select set root                  13                gmtvimgSelObject
  ![](img_14.gif){vspace="0" hspace="0" border="0"}       Reference features root          14                gmtvimgRefFeatures
  ![](img_15.gif){vspace="0" hspace="0" border="0"}       Feature from closed connection   15                gmtvimgQueryClosed
  ![](featree_16.gif){vspace="0" hspace="0" border="0"}   Static queues root               16                gmtvimgStaticQueues
  ![](featree_17.gif){vspace="0" hspace="0" border="0"}   Dynamic queue                    17                gmtvimgQueue
  ![](featree_18.gif){vspace="0" hspace="0" border="0"}   Static queue                     18                gmtvimgStaticQueue
  ![](featree_19.gif){vspace="0" hspace="0" border="0"}   Dynamic sub queue                19                gmtvimgSubQueue
  ![](featree_20.gif){vspace="0" hspace="0" border="0"}   Static sub queue                 20                gmtvimgStaticSubQueue
  ![](featree_21.gif){vspace="0" hspace="0" border="0"}   Dynamic queues root              21                gmtvimgQueues
  ![](featree_22.gif){vspace="0" hspace="0" border="0"}   Spatial models root / branch     22                gmitSpatialModels
  ------------------------------------------------------- -------------------------------- ----------------- -----------------------

The **Populate** method sets the mask color as red on the *ImageList*
control.

The items at each level of the tree, except the first, are sorted
alphabetically. Special sorting logic is applied to the contents of
categories. Within a category, the queries and feature classes are
grouped together and placed first, followed by the group of
sub-categories. The feature classes and queries are sorted within the
group alphabetically. Similarly, the sub-categories are sorted
alphabetically within the group. This is done to provide a cleaner and
more organized look, as well as to facilitate traversing the hierarchy
of items visually.
