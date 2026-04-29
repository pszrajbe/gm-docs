# PublishToCanvasService

The [PublishToCanvasService]{style="font-weight: bold;"} object is used
to instantiate and execute drawing to a designated canvas. There are
different canvases for different data formats such as KML and SVG. If
the canvas type is KML, the service instantiates the KML canvas and then
the KML canvas receives all of the drawing instructions from the map
display system.

[Typelib: ]{style="font-weight: bold;"}  [ProgID:
]{style="font-weight: bold;"}GeoMedia.PublishToCanvasService

  ---------------------- ----------------------------- -----
  Properties:                                           
  CanvasType             BSTR                          r/w
  InputBackgroundColor   ARGB                          r/w
  InputCoordSystem       IDispatch                     r/w
  InputLegend            IDispatch                     r/w
  InputRange             Variant (VT_ARRAY \| VT_R8)   r/w
  InputRotation          Double                        r/w
  OutputCanvasSize       Variant (VT_ARRAY \| VT_I4)   r/w
  OutputDataTarget       Variant                       r/w
  PropertySet            GMProperties                  r/w
  ---------------------- ----------------------------- -----

 

+---------------------------------------------------------+---+
| Methods:                                                |   |
+---------------------------------------------------------+---+
| Execute                                                 |   |
+---------------------------------------------------------+---+

 

 
