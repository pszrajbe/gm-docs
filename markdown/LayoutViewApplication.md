# LayoutView / Application

The [LayoutView]{style="font-weight: bold;"} object provides the
properties and methods that are necessary in which to customize the
application through automation. All of the applications\' related
objects that are exposed through automation can be accessed through the
[LayoutView]{style="font-weight: bold;"} object.

[Typelib:]{style="font-weight: bold;"}
GMLayout   [ProgID:]{style="font-weight: bold;"} n/a

  ------------------------------------------- ---------------------- -----
  [Properties:]{style="font-weight: bold;"}                           
  ActiveSection                               Section                r
  ActiveSelectSet                             SelectSet              r
  ActiveSheet                                 Sheet                  r
  ActiveTextStyle                             String                 r/w
  AreaDecimalPrecision                        PrecisionConstants     r/w
  AngleDecimalPrecision                       PrecisionConstants     r/w
  AngleUnit                                   ReadoutUnitConstants   r/w
  AreaUnit                                    ReadoutUnitConstants   r/w
  BrowserHome                                 String                 r/w
  ColorAbsolute                               Boolean                r/w
  DataBaseUnitsInMeters                       Double                 r
  DistanceDecimalPrecison                     PrecisionConstants     r/w
  DistanceUnit                                ReadoutUnitConstants   r/w
  FillStyles                                  FillStyles             r
  GridDisplay                                 Boolean                r/w
  GridSnapTo                                  Boolean                r/w
  HatchPatternStyles                          HatchPatternStyles     r
  LinearStyles                                LinearStyle            r
  OptionsColorHandle                          ColorConstants         r/w
  OptionsColorHighlight                       ColorConstants         r/w
  OptionsColorSelectedElement                 ColorConstants         r/w
  Parent                                      Object                 r/w
  PointStyles                                 PointStyles            r
  Printer                                     Printer                r
  Sections                                    Section                r
  Sheets                                      Sheet                  r
  SmartFrame2dStyles                          SmartFrame2dStyles     r/w
  SmartSketchCursorIntentZone                 Integer                r/w
  SmartSketchCursorToleranceZone              Integer                r/w
  StaticGridIndexCount                        Long                   r/w
  StaticGridSpacing                           Double                 r/w
  Zoom                                        Double                 r/w
  ------------------------------------------- ---------------------- -----

 

+-----------------------------------+-----------------------------------+
| **Methods:**                      |                                   |
+-----------------------------------+-----------------------------------+
| AddDocumentObjects                | \[in\] Document fromDocument,\    |
|                                   | \[in\] Long ArraySize,\           |
|                                   | \[in\] Variant ObjectArray,\      |
|                                   | \[out\] Long ArrayOutputSize,\    |
|                                   | \[out\] Variant ObjectOutputArray |
+-----------------------------------+-----------------------------------+
| Fit                               |                                   |
+-----------------------------------+-----------------------------------+
| FormatUnit                        | \[in\] UnitTypeConstants          |
|                                   | UnitType,\                        |
|                                   | \[in\] Double DataBaseUnits       |
+-----------------------------------+-----------------------------------+
| ModelToWindow                     | \[in\] Double modelX,\            |
|                                   | \[in\] Double modelY,\            |
|                                   | \[out\] Long windowX,\            |
|                                   | \[out\] Long windowY              |
+-----------------------------------+-----------------------------------+
| ParseUnit                         | \[in\] UnitTypeConstants          |
|                                   | UnitType,\                        |
|                                   | \[in\] String InputUnits          |
+-----------------------------------+-----------------------------------+
| ZoomArea                          | \[in\] Long windowX1,\            |
|                                   | \[in\] Long windowY1,\            |
|                                   | \[in\] Long windowX2,\            |
|                                   | \[in\] Long windowY2              |
+-----------------------------------+-----------------------------------+

 
