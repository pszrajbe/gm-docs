# EventControl Object

### Description

The **EventControl** object associates and disassociates an
[**EventServer**](BU_EventServer_Object.htm) object with one or more
**GMMapView** objects. The **EventControl** object also provides exposed
automation for responding to events occurring in an associated Map View.
The **EventControl** object handles the actual communication between a
Map View and an event. However, the methods, properties, and responses
to events are programmed through the **EventControl** object.

Methods for the **EventControl** object provide the following controls:

- Associate one or more **GMMapView** objects with an **EventService**
  object.
- Remove the associations between one or more **GMMapView** objects and
  an **EventServer** object.

Properties for the **EventControl** object provide the following
information and controls:

- Set or return the hesitation time.
- Set or return the hesitation time applied to events.
- Set or return additional information about the **EventControl**
  object.

The **EventControl** object is created by placing an **EventControl**
custom control on a form.

### Remarks

The **EventControl** object does not support named arguments.
