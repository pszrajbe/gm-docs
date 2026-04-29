## MFSupport Library Overview {#t380649 .heading2}

MFSupport is a COM library that provides support for grid analysis and
the linking of that analysis to GeoMedia. Developers can write GeoMedia
commands that both interact with GeoMedia and perform grid analysis
using components from Keigan Grid. MFSupport makes it possible for grid
analysis to persist and interact with a Geomedia warehouse.

Four of the MFSupport objects are organized in a hierarchical manner, as
follows:

[MFDatabase](mfdatabase.htm "MFDatabase Object (GeoMedia Grid)"){#h382991
.jumptemplate target="_self"}: a creatable object that handles the
creation and destruction of all MFConnection objects. All MFConnections
can be accessed via a collection in the MFDatabase object. The
MFDatabase object can be thought of as a GeoMedia Workspace.

[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
.jumptemplate target="_self"}: manages the addition, creation, and
removal of MFStudyArea objects contained in a connection or warehouse.

[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951
.jumptemplate target="_self"}: manages the creation, addition, and
removal of MFFeature objects. Also identifies a rectangular area within
which all MFFeature object coincide spatially. Stores cell resolution,
location and extent, and geographic projection and coordinate system
information.

[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (GeoMedia Grid)"){#h382956
.jumptemplate target="_self"}: represents a grid feature and stores
information such as feature name, path to grid layer disk storazge
location, grid layer data type (fixed or floating point), and geographic
projection and coordinate system information. A feature can be accessed
through the collection of MFFeature objects found in the MFStudyArea
object. The MFFeature objects in a collection coincide spatially with
the Study Area to which they belong.

The graphic below provides an example of the interrelation of these four
MFSupport collections. Clicking on any of the rectangles making up the
graphic will open a page providing an overview of that object.

![](383006.gif){#f383006 .embeddedgiffiletemplate height="390"
width="534" vspace="0" hspace="0" align="bottom" border="0"}

MFSupport also includes:

[CustomErrors](customerrors.htm "CustomErrors Object (GeoMedia Grid)"){#h383008
.jumptemplate target="_self"}: a creatable object allowing users to add
errors.

[ErrorMessage](errormessage_gg_mfsupportlib_errormessageobject.htm "ErrorMessage Object"){#h383009
.jumptemplate target="_self"}: stores error level, message, modulename,
prompttitle, and routinename attributes.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
