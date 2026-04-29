# Command / Commands

The [Command]{style="font-weight: bold;"} object is a GeoMedia command.
A collection of Commands can be connected to a Category or it can be
assigned to a MenuItem and then linked in to a MenuBar in the GeoMedia
framework.

[Typelib:]{style="font-weight: bold;"}
GeoMedia  [ProgID:]{style="font-weight: bold;"} GeoMedia.Command

  ------------- -------- ---
  Properties:             
  Application   Object   r
  CommandID     Long     r
  Description   String   r
  Parent        Object   r
  ProgID        String   r
  ToolTip       String   r
  ------------- -------- ---

[Commands]{style="font-weight: bold;"} is a collection of Command
objects assigned to a single category.

+-------------------------------------+------------------------+---+
| Properties:                         |                        |   |
+-------------------------------------+------------------------+---+
| Application                         | Object                 | r |
+-------------------------------------+------------------------+---+
| Count                               | Long                   | r |
+-------------------------------------+------------------------+---+
| Parent                              | Object                 | r |
+-------------------------------------+------------------------+---+

 

+---------------------------+---------+
| Methods:                  |         |
+---------------------------+---------+
| Item                      | \[in\]  |
|                           | Variant |
|                           | vIndex  |
+---------------------------+---------+
