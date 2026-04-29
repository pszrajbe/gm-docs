# SnapOptions

The **SnapOptions** object is populated by an operation of type Snap
with the processing options that determine its behavior.

**Typelib:** PPSupt   **ProgID:** PPSupt.SnapOptions

  ---------------------- --------------------- -----
  Properties:                                   
  FixedHeight            Double                r/w
  MaintainSlope          Boolean               r/w
  RasterNoiseTolerance   Double                r/w
  RasterSnapTypes        Long                  r/w
  RasterTolerance        Double                r/w
  SnapHeightMode         SnapHeightConstants   r/w
  SnapTolerance          Double                r/w
  SnapTypes              Long                  r/w
  RasterSnapTypes        Long                  r/w
  ---------------------- --------------------- -----

 

+:--------------------+:-----------------------------+
| Methods:            |                              |
+---------------------+------------------------------+
| GetClosedSymbolSize | \[out\] Double minimumSize,\ |
|                     | \[out\] Double maximumSize   |
+---------------------+------------------------------+
| GetOpenSymbolSize   | \[out\] Double minimumSize,\ |
|                     | \[out\] Double maximumSize   |
+---------------------+------------------------------+
| SetClosedSymbolSize | \[in\] Double minimumSize,\  |
|                     | \[in\] Double maximumSize    |
+---------------------+------------------------------+
| SetOpenSymbolSize   | \[in\] Double minimumSize,\  |
|                     | \[in\] Double maximumSize    |
+---------------------+------------------------------+

 
