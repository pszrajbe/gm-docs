#### Linear Link Quality Analysis Dialog Box {#t348551 .heading4}

The **Linear Link Quality Analysis** dialog box displays when you select
**Toolbox \> Conflation \> Quality Analysis**.  Use it to take a quick
\"snapshot\" showing an analysis of a linear linked queue that is
selected in Queued Edit.

### Dialog Box Options {#dialog-box-options .heading3}

**Link analysis**

**Unlinked sections**

Select this option if you want to review the links to see if any parts
of the Connection 1 or Connection 2 feature class remain erroneously
unlinked.

**Select features in**

Select a query or feature class.

**Select geometry in**

Select whether to compare the geometry in Connection 1 or Connection 2
to the queue or feature class that was selected in the **Select features
in** field.

**Overlapping links**

Select this option if you want to review the places where the same
portion of either the Connection 1 or Connection 2 feature class is
addressed by more than one link record. The goal of this option is to
eliminate confusion by ensuring a 1-to-1 correlation between the feature
classes.

**Select geometry in**

Select whether to compare the geometry in Connection 1 or Connection 2.

**Link interrogation**

Select this option if you want to review links where any of the
following is true:

\- The orientation of the Connection 1 link is significantly different
from the orientation of the Connection 2 link.

\- The coordinate columns do not match the link geometry.

\- The Connection 1 link geometry and the Connection 2 link geometry are
very close such that you may want to accept the link.

**Output query as**

**Query name**

Type a name for the query, or accept the default name of **Link Query**.

**Description**

*Optional:* Type a description of the query.

**Display query in map window**

Check this box if you want to output the results of the query to the map
window.

**Map window name**

Type the name of the map window in which to display the query results.

**Style**

*Optional:* Click **Style** and change the default style on the GeoMedia
**Select Style** dialog box.

**Display query in data window**

Check this box if you want to output the results of the query to the map
window.

**Data window name**

Type the name of the data window in which to display the query results.
