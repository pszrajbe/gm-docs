# Snap Operation

The Snap operation calculates a snap point on a given geometry of a
feature. It lets the user define the list of candidate geometries. It
then loops through each of the candidates, calculating a snap point if
one exists. It chooses the best snap point based on a default set of
behaviors. These behaviors are the same as those used in the GeoMedia
Snap Service.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomSnapAdvisor**](PW_CustomSnapAdvisor_Object.htm) object.
