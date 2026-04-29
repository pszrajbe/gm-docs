# GMDigitizingTabletInterface Object

### Description

The **GMDigitizingTabletInterface** object manages the input from a
digitizing tablet and passes it to a Map View or to a command in a
generic manner. It encapsulates the Wintab™ API functionality necessary
to manage Wintab-compliant pointing input devices such as digitizing
tablets.

The information needed from a client to set up the
**GMDigitizingTabletInterface object** includes a pointer to the Map
View and pointer to a **LeastSquares** object (normally provided by a
**Digitizer Setup** command). However, the Digitizing Tablet Interface
operates without references to either of these objects.

During operation, messages from the tablet provide input to the control.
If the map context is active, the output consists of point coordinates
and cursor action information. The **GMDigitizingTabletInterface**
object also supports mouse events (click, double click, move, button
down, and button up).

The **GMDigitizingTabletInterface** object receives Wintab-defined
messages (sent from the tablet to the application). The object
transforms the coordinates and maps the events to equivalent Windows
mouse events. It then sends them to the
**GMMapView**.**BroadcastWorldPoint** method. It also sends them to the
object\'s container as events. If no Map View is defined, the object
only sends the events.

Events allow clients to process the input with their own code (if
needed) For example, code can be included to apply a custom coordinate
transformation. Event code can also process button presses that have a
special meaning for the application. For example, code for a specific
button can supply a request to set the digitizer to the default system
context.

### Remarks

WinTab is a standard programming interface for using digitizing tablets
and other advanced pointing devices with Microsoft Windows ®. Wintab
drivers are supplied by all the major digitizer tablet manufacturers.

A fundamental concept in Wintab is that of tablet contexts. These are
structures containing the attribute values for various parameters that
govern how the tablet sends data to the application. These can include
the active area of the tablet, the type of information to return, and so
forth.

The **GMDigitizingTabletInterface** object recognizes two context types:
a "default system context" and a "map context". When a map context is
enabled, all digitizer input is processed by the
**GMDigitizingTabletInterface** object. When no map context is enabled,
the "default system context" is enabled. This maps the digitizer tablet
directly to the whole screen (by way of the operating system). The
**GMDigitizingTabletInterface** object does not receive data from the
tablet while the default system context is enabled.
