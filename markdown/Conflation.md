### Conflation {#t341693 .heading3}

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
This topic applies to the GeoMedia Professional Tier only.

Conflation is the process of comparing two datasets containing multiple
representations of the same features and selectively combining their
geometries and attributes to create a single representation. Although
the most common example of conflation is combining the geometry of one
dataset with the attributes of another, you can also incorporate more
complex cases such as combining geometries from both datasets and/or
combining attributes from both.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} To ensure maximum success of the
feature linking and conflation processes, we strongly recommend that you
first validate the datasets by using the **Geometric Validation**
commands: **Validate Geometry** and **Validate Connectivity**.

![reference_icon](reference_icon.png){#f770312
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} For information about how
coordinate systems are handled in Conflation, see [Coordinate System
Handling with the Data Integration and Validation
Tools](how_coordinate_systems_are_handled_in_geomedia_fusion.htm "Coordinate System Handling with the Data Integration and Validation Tools"){#h648014
.jumptemplate target="_self"}.

Workflow and Dataflow

A complete conflation workflow consists of the processes shown in the
following diagram and described below.  

![](o342080.png){#f342080 .hgdalloutputslinkedgeomediatemplate
height="40" width="117" vspace="0" hspace="0" align="bottom" border="0"}

![](o342081.png){#f342081 .hgdalloutputslinkedgeomediatemplate
height="618" width="603" vspace="0" hspace="0" align="bottom"
border="0"}

Create and Modify Link Rules

First, use [Manage Conflation
Rules](manage_conflation_rules.htm "Manage Conflation Rules"){#h376377
.jumptemplate target="_self"} to create \"rules\" that define conditions
to be used to match (link) pairs of feature data in the two datasets
that are assumed to represent the same feature. You can also specify
additional rules for how the data for the selected linked features is
combined into one dataset or query of the preferred geometry and
attributes. The created rules are stored in an Access warehouse.

Link Datasets

Second, use [Create Conflation
Links](creating_links.htm "Creating Conflation Links"){#h762902
.jumptemplate target="_self"} to link rules previously defined, to
examine one or more datasets, and to create candidate links between
features based on characteristics defined by the rules. Information
about each link is stored in another Access warehouse.

View Link Sets (Optional)

Third, optionally use [Create Conflation Link
Queues](create_link_queues.htm "Creating Link Queues"){#h342193
.jumptemplate target="_self"} to review the created link sets in Queued
Edit. You can accept or reject links anytime while reviewing the queue
in Queued Edit.

Add Links (Optional)

Fourth, optionally use [Add Conflation
Links](add_conflation_links_dockable_control.htm "Add Conflation Links Dockable Control"){#h762903
.jumptemplate target="_self"} to manually add new links. You must have
already created queues with the **Create Conflation Link Queues**
command.

Adjust Links (Optional)

Fifth, optionally run [Adjust Linear Conflation
Links](Adjust_Linear_Links.htm "Adjust Linear Links"){#h762904
.jumptemplate target="_self"} to edit candidate linear links using the
graphic Queued Edit capabilities of GeoMedia Professional. The links
database is updated with your changes. You must have already created
queues with the **Create Conflation Link Queues** command.

Conflate Datasets

Finally, process the datasets in conjunction with the reviewed link
information and feature-specific conflation rules (defined earlier with
**Manage Conflation Rules**) to perform the actual conflation. The form
and nature of how conflation is to occur for any features that do not
have specific rules defined, as well as instructions on how to handle
unlinked features, is defined as part of this step using [Conflate
Data](ConflateData.htm "Conflate Data"){#h376362 .jumptemplate
target="_self"}. The output of this step is revised (conflated) data,
which is stored in a query or warehouse of your choice.
