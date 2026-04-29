# GMPrecisionCoordinate Object

### Description

The **GMPrecisionCoordinate** control is an ActiveX control for
displaying and entering precise geographic or projected absolute
coordinates and azimuth-distance or bearing-distance relative
coordinates within a Map View. When used within the GeoMedia, GeoMedia
Viewer, and GeoMedia-based industry products and third-party
applications, the control is restricted to only displaying precision
coordinates. Within the GeoMedia Professional and GeoMedia
Professional-based industry products, the ability to enter precision
coordinates is also enabled. When it is used for entering precision
coordinates, this control generates a **MouseDown** event in the active
Map View. The event is processed by all commands listening for
**MouseDown** events (such as **Feature** **Placement** commands,
**View** commands, and custom commands added by users).

This **GMPrecisionCoordinate** control can be used in any custom
application which has access to the following objects: **Map View**,
**EventServer**, and **PreferenceSet**. The control provides an
automation interface that provides the required objects to the control
at runtime, and allows the programmatic entry of coordinates.

### Remarks
