### Command Classification {#t158730 .heading3}

Classify your command as modal or modeless. Select one of the following
options.

## Dialog Box Options {#dialog-box-options .heading2}

**Modal**

Modal commands take control of the entire application until the commands
complete their function. This group includes all of the commands that
display dialog boxes for collecting user input before performing their
tasks (e.g. File Open), all object-action commands which are enabled
when their required type of object is selected (user interaction occurs
before the command is started), and all commands which require no
further user interaction after the command is started.

**Modeless (several types)**

Modeless commands briefly take control of the application to create or
connect to windows. These commands consist of two phases: setup (modal)
phase, and listening phase. During the setup phase, these commands may
create new modeless windows or start listening to events from existing
windows. Modeless commands return control to the application. After the
overall application is released to respond to events, these commands are
still active. Modeless commands may listen for events from the windows
they create or to which they attach. Modeless commands remain active
until they receive an event instructing them to deactivate. Some
commands require the user to interact with the product while the form is
displayed. Such a form is referred to as modeless. If you need to have
the form displayed while you are moving the mouse over the application
window, the form must be modeless.

Beginning with GeoMedia Desktop 2022, a map viewing tracker command is
automatically launched at startup and runs continuously during the
GeoMedia session. Its job is to interpret mouse wheel (middle mouse
button) events in order to provide a built-in zoom and pan capability
during the lifetime of all modeless commands. If a modeless command is
to provide its own alternative use of the mouse wheel during its
lifetime, then this built-in behavior must be disabled. To disable this
behavior, use the Application.PreferenceSet object to set the value of
the session preference \"MouseWheelZoomAndPan\" to a boolean value of
false. To re-enable it, set this session preference value to true. Keep
in mind that all active modeless commands are affected by this session
preference. Be sure to re-enable it when your command terminates.

For easier configuration, you can choose from several types of modeless
commands:

**Modeless without listening to map view events**

These commands do not listen to map view events. Because of this
setting, the command will not automatically deactivate by pressing the
ESC key, so you must include code to deactivate the command otherwise it
will stay active until GeoMedia is closed.

The remaining types of modeless commands are listener-type commands. By
default, these commands can be deactivated by pressing the ESC key.
GeoMedia contains map and data views, plus any number of modeless dialog
boxes created by specific commands. Many different kinds of commands
listen to and process events in the Map View. These modeless commands
may want to receive keyboard and mouse events from the Map View.
Subsequent options groups will assign the commands particular properties
based on their simultaneous access requirements. Examples are Zoom In,
Zoom Out, any Place or Edit Feature command, and the Map View Select
Tool.

**Modeless tracker with custom command startup requirements**

This choice means that the command developer is fully responsible for
handling Map View collisions when the command is activated. This command
server implements the **CanActivate** method and uses the
**GetListeners** method on the **GMViewListeners** object to process the
colliding Map View Listeners. **Scale Bar** and **Mouse Data Point
Readout** are examples of these kind of commands. Any number of these
commands can be listening to a map view. Listeners in this group are not
affected by the other groups since they are non-conflicting commands.

**Modeless listener of active map view**

If you select this option, in the information group list two
supplementary groups appear: **Map View Events, View Listener Command
Type**.

This choice indicates that when this command starts up, it takes control
of events entered in the active Map View. The default GeoMedia action is
applied to any collisions with other commands in this view.

See [Map View events](map_view_events.htm "Map View Events"){#h1004172
.jumptemplate target="_self"} and [View Listener Command
Type](viewlistenercommandtype.htm "View Listener Command Type"){#h1004173
.jumptemplate target="_self"} for more information.

**Modeless listener of all map views**

If you select this option, in the information group list two
supplementary groups appear: **Map View Events, View Listener Command
Type**.

This choice indicates that when this command starts up, it takes control
of events entered in all Map Views. The default GeoMedia action is
applied to any collisions with other commands in this view.

You may also assign the following specification for your command by
selecting this check box:

**Notify the command about new map views**

This choice indicates that this command should be notified when a new
view is created and when it is already listening to other Map Views. If
commands want to listen to all map views, the commands are notified.
