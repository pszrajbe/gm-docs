# LRSEventOccurrencePipe Object

### Description

The **LRSEventOccurrencePipe** object provides an interface for
calculating the occurrence value for dynamic segmentation events. This
pipe provides the ability during dynamic segmentation to calculate an
occurrence value when multiple events occur at the same location. For
example, if five accidents all occurred at milepoint 7.3 on highway 20,
an offset based on the occurrence value is provided, so that the results
are displayed in increasing distance away from the center line of the
road at milepoint 7.3. These results provide a clear display of the
overlapping events in a map window.

The **LRSEventOccurrencePipe** allows resolution of multiple events that
occur at the same location by assigning different offset distances so
that events are not displayed on top of one another. This dynamic
segmentation capability lets you see the overlapping (and not just
touching) events (from the same event feature class) more clearly in the
map window.

The output recordset of the **LRSEventOccurrencePipe** has the
*Occurrence* field, which can be used as the offset attribute field in
dynamic segmentation for the final display. Since all of overlapping
events are calculated to have different occurrence values, selecting the
*Occurrence* field as the offset attribute field during dynamic
segmentation displays all of the overlapping output segments at
different offsets from the LRS centerline, and therefore provides
resolution of multiple events. The occurrence value for each of the
overlapping events is calculated to keep the geometry compact by
allowing all of the non-overlapping events to share the same occurrence
value.

The pipe can compute occurrence values for linear as well as for point
events. The display of the dynamic segmentation graphic output by
selecting the occurrence value is as follows (the grayed features
represent the display of the events by dynamic segmentation):

![](LRSEventOccurrencePipe.gif){vspace="0" hspace="0" border="0"}

The pipe's **MeasurementTolerance** property provides flexibility in
assigning occurrence values. For point events, you can specify a
tolerance to treat all events that lie within the tolerance value of
each other as multiple occurrences. For linear events, you can specify
the tolerance to treat all events that are approximately end-to-end and
overlap less than the tolerance value as a single occurrence of each
event.

This pipe takes one input event recordset, and generates an output
recordset that appends an additional Occurrence field to all of the
fields of the input recordset that contain the occurrence value for each
of the events in the input recordset. Therefore, the number of the
records in the output recordset are the same as that of the input
recordset.

This pipe expects the events of event reference type to be only of the
*Measure* type. If the event feature class is defined in an event
reference type other than Measure, it first needs to be converted to the
Measure type using the **LRSEventOccurrencePipe**.
