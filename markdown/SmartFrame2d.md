# SmartFrame2d Object

           

Description

The SmartFrame2d object serves as a place holder for an OLE object.
SmartFrame2d objects are shapes (rectangles or ellipses) on a Sheet
object that enclose embedded or linked object(s) and maintain some
intelligence about the data in that frame.  The contained OLE object may
be 2-dimensional or 3-dimensional, but it is mapped to a 2-dimensional
space.  SmartFrame2d objects have access to information about the data
in the frame, which includes the following:

     - A transformation matrix to convert between the framed object\'s
local coordinate system and the containing document\'s coordinate
system.

     - Rules for allowable methods such as scaling, cropping, moving,
rotating.

     - Frame display where symbology shows the state of a framed object
(for example, linked embedding or a link that needs updating),

     - Link update rules (automatic or manual).

     - In-place activation rules.

     - Knowledge about favorite commands.

     - Knowledge about a preferred file location or an extension that is
used to first associate the file to a frame.

     - Knowledge for converting between links, embedded data, and native
data.

     - Descriptive textual data about links or embedded data.

     - Knowledge of whether the framed object is 2-dimensional or
3-dimensional.

Initially, an empty SmartFrame2d object can be created without
specifying an object to be linked or embedded.  A SmartFrame2dStyle
object must be created to define the preferred style for the Sheet
object.  Otherwise, the default style is used for the sheet.   A
SmartFrame2dStyle object has properties that affect how the object
contained by the SmartFrame2d object can be manipulated.  For example, a
SmartFrame2d object that is based on a reference file style may align
the origin of the external file with the file, or it may provide an
option to scale the contents.

Remarks

The SmartFrames2d collection object, accessed from the Sheet object,
comprises the methods that allow creation of a SmartFrame2d object.
