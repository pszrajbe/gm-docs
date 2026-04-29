# LRSDynamicSegmentationPipe Object

### Description

The **LRSDynamicSegmentationPipe** is designed to generate geometry for
data in a recordset that contains dynamic segmentation events. The
**LRSDynamicSegmentationPipe** uses a recordset containing LRS features
as a linear referencing scheme to locate the Event records in the Event
recordset. The LRS recordset and Event recordset must have a set of key
fields and a linear referencing scheme in common. If the Event recordset
is of type Marker Offset, either the LRS recordset must contain internal
markers or a Marker recordset needs to be passed to the pipe. The LRS
Recordset, Marker recordset, and Event recordset must have a set of key
fields and a linear referencing schema in common.

For the case in which no Markers are involved, the pipe will take as
input the LRS recordset, Event recordset, and the necessary fields for
performing the dynamic segmentation. These fields can be divided into
two groups: the fields related to the LRS recordset and the fields
related to the Event recordset. The fields in the first group include
the LRS Key fields of the LRS recordset, the LRS model, the measure
fields, and the measurement unit. The fields of the next group include
the LRS Key fields of the Event recordset, the geometry fields, the
Event type, the Event reference type, and the Event measurement unit. If
the Event Reference Type is Internal Marker, all of the fields listed
above must be specified; and the Marker Name fields in the LRS recordset
and the corresponding Marker Name field in the Event Recordset need to
be passed to the pipe. If the Event Reference Type is External Marker, a
Marker recordset, the Marker\'s LRS Key fields, the measure of the
Marker, the Marker Name, and the Marker measurement unit also need to be
passed to the pipe.

The **LRSDynamicSegmentationPipe** has the ability to display the
resultant geometry offset to the side of the LRS. The user can specify a
fixed offset, a scaled offset, or a combination of the two. A Fixed
Offset is a simple constant value assigned to NumericOffset property. A
Scaled Offset is based on an Attribute value of the Event being
processed. AttributeOffsetFieldName property should be set to the name
of a Gfield name in the event recordset whose contents are used for
scaled offset. A user defined scale factor can also be applied to offset
output geometry with a pleasing display at the view scale the user
intends to use.

The **LRSDynamicSegmentationPipe** has the ability to create dynamically
segmented point events that are rotated. The output points can be
aligned to the LRS at the position they are generated, a fixed rotation
angle can be defined, an attribute field can be selected to pull a
rotation angle from, or a combination of any of the three. For example,
the user could choose Align to and then rotate by 90 degrees. Angles for
point rotation stored in the database will typically be in decimal
degrees, so there is no requirement to allow specification of the unit
and format of the angles in the attribute field. Functional Attributes
can be used to convert angles to decimal degrees before use in this pipe
if necessary.

The pipe will generate an output recordset that contains dynamic
segmentation results for each record in the input Event recordset.
Multiple linear referencing schemes are supported. The LRS recordset
must contain linear geometry.

The dynamic segmentation process is a two-stage operation wherein each
row in the Event recordset is initially matched to one or more rows in
the LRS recordset by matching the LRS Key fields between the two
recordsets. If a match was made, the location of the event is derived by
using the linear measures to interpolate starting and, depending on the
event types, ending events over the LRS to derive either point or linear
geometries.

Beginning with version GeoMedia Transportation 5.1, the ability to
specify the direction of the LRS geometry is provided. If the digitizing
direction of the LRS geometry is in the reverse direction of *begin
measure to end measure*, the LRS geometry is reversed before the
geometry is extracted. For example, suppose the user has a route in
which some of the segments are not in the direction of the route
direction. With this functionality, the user can specify the direction
of each segment, and the pipe will segment the events correctly.
