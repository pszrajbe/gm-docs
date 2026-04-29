# LRSPrecisionLocationService Object

### Description

The **LRSPrecisionLocationService** is used to calculate LRS keys,
measures, and marker offsets from X,Y locations with respect to a Linear
Referencing System (LRS), and vice versa. In the desktop environment,
the service is used to return LRS information from input points from the
map view, or to return an X,Y point from the input LRS location
information. The service is also intended to be used in the web context.
Based on an X,Y location, the LRS keys, measures, and marker offsets are
returned for display to the user. Alternately, the service can find and
return a point on an LRS feature when the user supplies key values and a
measure, or key values and a marker name and offset.

The **LRSPrecisionLocationService** can handle two LRS types, Measure or
Duration, and three Marker types, No Markers, Internal Markers, or
External Markers. The service uses a number of properties to return
outputs from the methods. Some or all of the properties are required to
be set, depending on the **LRSType** and **MarkerType**.

The **LRSPrecisionLocationService** uses a tolerance value from
GeoMedia's GeoMath library when comparing floating point numbers to
determine if they are equal. By default, this tolerance value is set to
0, but it can be reset by the user. Typically, in GeoMedia, the
tolerance value is set to the numeric equivalent of 1cm on the earth for
the coordinate system of the LRS feature.

Once the appropriate properties are set, the user calls the appropriate
**LocationBy\...** method, and obtains the calculated information from
the **OutputLRSKeys**, **OutputMeasures**, **OutputMarkerNames**,
**OutputMarkerOffsets**, and **OutputPoints** properties.

Beginning with GeoMedia Transportation version 5.1, the ability to
specify the direction of LRS geometry is provided. If the digitizing
direction of the LRS geometry is in the reverse direction of *begin
measure to end measure*, the LRS geometry will be reversed before the
geometry is extracted. For example, the user may have a route in which
some of the segments are not in the direction of the route direction.
With this functionality, the user can specify the direction of each
segment and the service performs correct Readout/Keyin.

### Remarks
