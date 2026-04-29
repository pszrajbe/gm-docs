# LRSEventConversionPipe Object

### Description

The **LRSEventConversionPipe** is designed to convert event data from
any supported event reference type to any other supported event
reference type. These supported types include Measure, Duration,
Coordinate, and Marker.

The **LRSEventConversionPipe** pipe takes as input one event recordset
and properties that are necessary for performing the conversion. The
result is an output recordset that contains all the fields from the
input recordset along with the additional fields and their calculated
values. The additional fields that are added include one to four new
event fields and a status field. The status field provides the
descriptive information about the outcome of the event conversion
process. This pipe does not generate geometry, so if the you want to see
the result of **LRSEventConversionPipe** in a map window, you need to
perform dynamic segmentation on the result of Event Conversion.

The **LRSEventConversionPipe** also supports event occurrence workflows.
Since the **LRSOccurrencePipe** can compute occurrence values only for
events of measure type, you can use the **LRSEventConversionPipe** to
compute occurrence values for events of all reference types, by first
converting them to measure type.

### Remarks
