###### Area Filter Tab {#t342899 .heading6}

The **Area Filter** tab lets you define and specify a spatial filter and
spatial operator that filter and limit the data processed by the Schema
Remodeler utility.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Defining an **Area Filter** is
optional.  If defined, the spatial filter is applied globally to all
data that is transformed.  A spatial filter can also be specified on a
feature-class-by-feature-class basis by defining spatial
transformations.

### Tab Options {#tab-options .heading3}

**Area filter**

An area filter can be selected from this drop-down listbox. The listbox
is populated from the *SpatialFilter* feature class that is stored in
the transformation warehouse.  Filters can be added, deleted, or
modified by selecting **Launch GeoMedia Pro**.  This option lets you use
GeoMedia Professional to manipulate the *SpatialFilter* feature class.

**Launch GeoMedia Pro**

This button activates an instance of interactive GeoMedia Professional.
 You can add, delete, or modify records in the *SpatialFilter* feature
class by using GeoMedia Professional.

**Spatial operator**

This option lets you select the spatial operator to be used with the
spatial filter.  The list consists of the following operators:

- **SpatialFilter Contained By Area** (*gdbEntirelyContainedBy*)
- **Entirely Inside** (*gdbEntirelyContains*)
- **Overlap** (*gdbTouches*)
- **Does Not Overlap** (*gdbNotTouches*)

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
The Coordinate system type of the *SpatialFilter* is *Geographic*.  The
*SpatialFilter* feature is transformed by Schema Remodeler to the
coordinate system of the source data when it is applied.
