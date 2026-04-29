# SmartFrame2dStyle Object

           

Description

The SmartFrame2dStyle object is the style object that contains
properties that define the behavior of a SmartFrame2dStyle object.  Many
of the properties are used only by commands that create and manipulate a
SmartFrame2d object.  They are not used by the SmartFrame2d object
internally.

A SmartFrame2dStyle object comprises properties that control how the
SmartFrame2d object behaves as follows:

     - Specifying a default command for a contained object of the
SmartFrame2d object.

     - Determining that the contained object is read-only.

     - Specifying that the user cannot move the SmartFrame2d object by
dragging.

Retrieve existing styles from the SmartFrame2dStyles collection object,
which is accessed from the Document object.

Remarks

The BehaviorDefaults property returns the SmartFrame2dStyle object,
which contains a list of properties that are not reapplied to the
SmartFrame2d object after defining it the first time.  That is, if these
defined properties change, objects that used the properties are not
changed.
