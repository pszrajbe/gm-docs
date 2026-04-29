# Advisors Overview

Advisors are objects that serve as liaisons between operations that are
being customized and the custom event handler objects written by the
user to customize the operations. Each operation uses a specific Advisor
object to raise events to the custom event handler object. The custom
event handler object must respond to events from the Advisor objects
appropriately for the operation being customized; for example, to
customize the Properties operation, a custom event handler object must
respond to events from the **PropertiesAdvisor** object.

The events raised through the Advisor objects notify the custom event
handler object when the operation is about to perform some unit of work.
This gives the custom event handler object the opportunity to add some
functionality or to completely replace functionality in some cases. For
example, the Properties operation will raise the
**BeginDisplayPropertiesDialog** event to notify the custom event
handler object that the process of displaying the Properties dialog box
is about to begin.

The custom event handler object can perform some tasks before the dialog
box is displayed. It could also tell the operation not to display the
Properties dialog box, and then to display its own dialog box instead.
Most events are raised in pairs. For example, after raising the
**BeginDisplayPropertiesDialog** event, the Properties operation will
raise the **EndDisplayPropertiesDialog** event to notify the custom
event handler object that the process of displaying the Properties
dialog box has been completed.
