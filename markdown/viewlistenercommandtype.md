### View Listener Command Type {#t158736 .heading3}

Map View Listeners can be partitioned into four main groups based on
their simultaneous access requirements.

## Dialog Box Options {#dialog-box-options .heading2}

Select only one of the following to classify the Map View Listener
command type:

**Selection command**

A command such as **Select Tool** is a member of the first listener
group, which is the lowest-priority group. Only one command at a time
from this group can be listening to a map view. A new listener from this
group terminates any existing listener from this group or a
higher-priority group of Map Listeners (**Placement** and **Edit** or
**View Change** and **Define Subview**) if termination is permitted by
the old listener. A new command takes control away from the same or
higher-priority groups when the **GMViewListeners** object calls the
**RemoveView** method. Any new command from a higher-priority group
temporarily steals events from commands in this group when the
**GMViewListeners** object calls the **IgnoreEvents** method.

**Placement command**

A command such as **Insert Feature** is a member of the second listener
group. Only one command at a time from this group can be listening to a
map view. A new listener from this group terminates any existing
listener from this group or a lower-priority group of Map Listeners
(**View Change** and **Define Subview**) if termination is permitted by
the old listener. A new command takes control away from the same or
lower-priority groups when the **GMViewListeners** object calls the
RemoveView. The **RemoveView** method is called by the
**GMViewListeners** manager whenever a new command wants to take control
of a view from a conflicting Map View Listener command. The pointer of
the window\'s view is passed as an argument. method. Any new command
from a higher-priority group temporarily steals events from commands in
a lower-priority group when the **GMViewListeners** object calls the
IgnoreEvents. **IgnoreEvents** method is called when the heuristic
algorithm, which manages listener command collisions at a view, decides
that this command should temporarily stop processing events from the
specified view. method.

**Edit command**

A command such as **Edit Geometry** is a member of the second listener
group. Only one command at a time from this group can be listening to a
map view. A new listener from this group terminates any existing
listener from this group or a lower-priority group of Map Listeners
(**View Change** and **Define Subview**) if termination is permitted by
the old listener. A new command takes control away from the same or
lower-priority groups when the **GMViewListeners** object calls the
**RemoveView** method. Any new command from a higher-priority group
temporarily steals events from commands in a lower-priority group when
the **GMViewListeners** object calls the **IgnoreEvents** method.

**View change command**

A command such as **Zoom In** is a member of the third listener group.
Only one command at a time from this group can be listening. A new
listener in this group causes any command in the lower-priority groups
to temporarily stop listening to events until the command in this group
completes. A new command takes control away from this group when the
**GMViewListeners** object calls the **RemoveView** method. Any new
command from a higher-priority group temporarily steals events from
commands in a lower-priority group when the **GMViewListeners** object
calls the **IgnoreEvents** method.

**Define subview command**

Commands such as **Print Area** and **Snapshot** are members of the
third listener group. Only one command at a time from this group can be
listening. A new listener in this group causes any command in the
lower-priority groups to temporarily stop listening to events until the
command in this group completes. A new command takes control away from
this group when the GMViewListeners object calls the **RemoveView**
method. Any new command from a higher- priority group temporarily steals
events from commands in a lower-priority group when the
**GMViewListeners** object calls the **IgnoreEvents** method.
