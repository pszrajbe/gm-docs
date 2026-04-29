# Operations Overview

An operation is a task or a set of tasks that can be performed on a
feature class, attribute class, or an association role class object.
Operations define the behavior of these objects. The feature class
operations that are implemented are Associate, Disassociate,
InsertFeature, InsertConnectedLine, InsertConnectedPoint,
ChangeFeatureClass, ChangeConnectedFeatureClass, SplitConnectedFeature,
SplitFeature, MergeFeatures, EditGeometry, EditConnectedGeometry,
MergeConnectedFeatures, Properties, and Snap. The association role class
operations that are implemented are UpdateSnappedFeature and
UpdateConnectedLine.

These operations are invoked by many of the commands in GeoMedia
Professional. For example, the Properties operation is invoked by the
Select Set Properties command. It is also invoked when clicking on the
Properties button on the Associations command dialog box. You can
customize operations to add to or replace some of the operations'
functionality by creating custom event handler objects. A custom event
handler object is a class that may be written in Visual Basic. It
responds to events raised by an operation by implementing an event
handler for that event. Operations raise events through *Advisor*
objects. Each operation uses a specific Advisor object. To customize the
functionality of an operation, an event handler must listen to the
appropriate Advisor object for the operation being customized.
