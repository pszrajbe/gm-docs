# Observation

[Observation]{style="font-weight: bold;"}

[Typelib:]{style="font-weight: bold;"} CCSCSServices   [ProgID:
]{style="font-weight: bold;"}n/a

  ------------------------ ------------------------ -----
  Properties:                                        
  AdjustedSystem1X         Double                   r
  AdjustedSystem1Y         Double                   r
  AdjustedSystem1Z         Double                   r
  AdjustedSystem2X         Double                   r
  AdjustedSystem2Y         Double                   r
  AdjustedSystem2Z         Double                   r
  Description              String                   r/w
  LinearModelResidual      LinearModelResidual      r
  Name                     String                   r/w
  NonlinearModelResidual   NonlinearModelResidual   r
  System1StdDeviationX     Double                   r/w
  System1StdDeviationY     Double                   r/w
  System1StdDeviationZ     Double                   r/w
  System1X                 Double                   r/w
  System1Y                 Double                   r/w
  System1Z                 Double                   r/w
  System2StdDeviationX     Double                   r/w
  System2StdDeviationY     Double                   r/w
  System2StdDeviationZ     Double                   r/w
  System2X                 Double                   r/w
  System2Y                 Double                   r/w
  System2Z                 Double                   r/w
  Type                     Constant                 r/w
  ------------------------ ------------------------ -----

[Observations]{style="font-weight: bold;"} is a collection of
Observation objects

+----------------------------------------+---------------------+---+
| Properties:                            |                     |   |
+----------------------------------------+---------------------+---+
| CheckPointCount                        | Integer             | r |
+----------------------------------------+---------------------+---+
| ControlPointCount                      | Integer             | r |
+----------------------------------------+---------------------+---+
| Count                                  | Integer             | r |
+----------------------------------------+---------------------+---+

 

+-----------------------+-------------+
| Methods:              |             |
+-----------------------+-------------+
| Add                   | \[in\]      |
|                       | Object      |
|                       | Observation |
+-----------------------+-------------+
| Delete                | \[in\]      |
|                       | Variant     |
|                       | vIndex      |
+-----------------------+-------------+
| DeleteAll             |             |
+-----------------------+-------------+
| Item                  | \[in\]      |
|                       | Variant     |
|                       | vIndex      |
+-----------------------+-------------+
