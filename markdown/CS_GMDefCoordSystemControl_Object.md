# GMDefCoordSystemControl Object

### Description

The Coordinate System Dialog Control provides a graphical user interface
for you to define or review the properties of a **CoordSystem** object
and all of its contained objects (**RefSpaceMgr**, **GeogSpace**,
**ProjSpace**, **PaperSpace**, and **UnitsAndFormatSpec**). This control
is invoked from many places in the GeoMedia suite of applications,
including the DefCSF utility, the DatabaseUtilities utility, and
GeoMedia commands such as **Define GeoWorkspace Coordinate System** and
**Feature Class Definition**. Various applications of the control can
and do require that the control limit its presentation in ways such as
only display certain tabs, hide or display 3-D aspects of coordinate
system definition, or be used as review-only.

The Coordinate System Dialog Control is a stand-alone OCX. It is coded
in VC++ using MFC base classes and is not a part of any package. It has
a set of properties which callers use to supply it with the
**CoordSystem** it is defining and to configure its presentation
(caption, what tabs are seen, is it read/write or read-only, should it
suppress 3D aspects, and so forth). The control\'s **Show** method is
used to invoke the dialog box. The tabs on the dialog box mirror the
reference spaces which are defined by a **CoordSystem** object - Storage
space, Projection space, Geographic space, and Paper space.
Additionally, Units and Formatting information is presented, based upon
the **UnitsAndFormatSpec** object contained within a **CoordSystem**.
The control presents the many different combinations of defining
parameters for projection algorithms using a suite of projection
parameters dialog boxes which are reached from the Projection space tab.
Thus, the control necessarily contains knowledge of the different
projection algorithms available within the **ProjSpace** object. When
new projection algorithms are introduced into the CoordSystem /
ProjSpace, the Coordinate System Dialog Control is thus also impacted. A
sub-dialog box is also presented from the Geographic space tab, to
present parameters of the reference ellipsoid used by the chosen
geodetic datum. This ellipsoid parameters dialog box is the same for all
coordinate systems.
