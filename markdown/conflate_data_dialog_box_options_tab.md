#### Conflate Data Dialog Box Options Tab {#t341814 .heading4}

This dialog box displays when you select **Toolbox \> Conflation \>
Conflate Data** and select the **Options** tab.  Use it to specify how
conflation is to be performed.

### Tab Options {#tab-options .heading3}

**Output unlinked features from**

Select the **Connection 1** and/or **Connection 2** check box to include
unlinked features from these connections in the conflated output.

**When conflating linked linear to linear features**

Select **Output the entire geometry of a linked feature** if you want to
place the entire geometry of a linked linear feature into the conflated
output.  Or select **Output segments of a linked feature** to output
segments of a linked linear feature into the conflated output.  Linked
segments are included.

**Output unlinked segments of linked features from Connection 1**

Outputs the unlinked segments of a linked linear feature from Connection
1 into the conflated output.  The unlinked segments are output in
addition to the linked segment(s).

**Output unlinked segments of linked features from Connection 2**

Outputs the unlinked segments of a linked linear feature from Connection
2 into the conflated output.  The unlinked segments are output in
addition to the linked segment(s).

**Merge segmented features**

Merges segmented features in the conflated output.  When selected, the
segments of linear features, which were segmented by the linking
process, are then merged back into a single feature.  If a connector
vector is generated between a linked segment and unlinked segment, it is
merged into the geometry to form a single feature rather than being
output as a separate feature class.

**When no conflate data rule exists use**

Select the source for feature class names, attributes, and geometry when
no specific conflate data rule has been defined for a feature class pair
in Manage Conflation Rules.

**Feature class names from**

Select the Connection 1 or Connection 2 feature class names for the
conflated features.

**Feature attributes from**

Select the feature attributes from Connection 1 or Connection 2 for the
conflated features.

**Geometry from**

Select the feature geometry from Connection 1 or Connection 2 for the
conflated features.
