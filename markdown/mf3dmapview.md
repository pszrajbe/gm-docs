### MF3DMapView Object (Keigan Grid) {#t380985 .heading3}

The MF3DMapView object provides the properties, methods, and events to
control the appearance of a 3D viewing window, manipulate the displayed
data, and receive notification of changes. While many of these
properties, methods, and events are \"stock,\" others are unique to this
object.

The 3DMapView object renders a three-dimensional scene from one or more
raster maps. One layer is designated as the \"digital elevation model,\"
or surface area. This layer can represent elevation or other data that
can be visualized as a surface. The other, optional, layers are viewed
as draped overlays, providing spatial context. The vertical exaggeration
of the surface layer and layer visual interaction can be adjusted by the
user.

Three-dimensional viewing tools can be used to specify the field of
view, and to manually move the viewpoint, to navigate the view scene in
\"free fly\" mode, or to traverse a recorded fly path, add visual
\"fog\" and specify its color, and specify the 3D View background color.
The individual cell values of the surface layer can be queried and
edited.

## Properties {#p35126512 .heading2 fragmentid="900"}

- [[ActiveViewPoint](activeviewpoint.htm "ActiveViewPoint Property (MF3DMapView - Keigan Grid)"){#h383535
  .jumptemplate target="_self"}]{#p35126513}
- [[BackgroundColor](backgroundcolor.htm "BackgroundColor Property (MF3DMapView - Keigan Grid)"){#h383536
  .jumptemplate target="_self"}]{#p35126514}
- [[CellSkipping](cellskipping.htm "CellSkipping Property (MF3DMapView - Keigan Grid)"){#h383537
  .jumptemplate target="_self"}]{#p35126515}
- [[FlyPathSpeed](flypathspeed.htm "FlyPathSpeed Property (MF3DMapView - Keigan Grid)"){#h383538
  .jumptemplate target="_self"}]{#p35126516}
- [[Fog](fog.htm "Fog Property (MF3DMapView - Keigan Grid)"){#h383539
  .jumptemplate target="_self"}]{#p35126517}
- [[FogColor](fogcolor.htm "FogColor Property (MF3DMapView - Keigan Grid)"){#h383540
  .jumptemplate target="_self"}]{#p35126518}
- [[FOV](fov.htm "FOV Property (MF3DMapView - Keigan Grid)"){#h383541
  .jumptemplate target="_self"}]{#p35126519}
- [[MapViewTool](mapviewtool.htm "MapViewTool Property (MF3DMapView - Keigan Grid)"){#h383542
  .jumptemplate target="_self"}]{#p35126520}
- [[RasterLayers](rasterlayers_kg_mf3dmapviewlib_mf3dmapviewobject_p.htm "RasterLayers Property (MF3DMapView - Keigan Grid)"){#h383543
  .jumptemplate target="_self"}]{#p35126521}
- [[RenderingMode](renderingmode.htm "RenderingMode Property (MF3DMapView - Keigan Grid)"){#h383544
  .jumptemplate target="_self"}]{#p35126522}
- [[SuppressDraw](suppressdraw.htm "SuppressDraw Property (MF3DMapView - Keigan Grid)"){#h383545
  .jumptemplate target="_self"}]{#p35126523}
- [[VerticalExaggeration](verticalexaggeration.htm "VerticalExaggeration Property (MF3DMapView - Keigan Grid)"){#h383546
  .jumptemplate target="_self"}]{#p35126524}
- [[ViewPointList](viewpointlist.htm "ViewPointList Property (MF3DMapView - Keigan Grid)"){#h383547
  .jumptemplate target="_self"}]{#p35126525}
- [[WidthHeightScaling](widthheightscaling.htm "WidthHeightScaling Property (MF3DMapView - Keigan Grid)"){#h383548
  .jumptemplate target="_self"}]{#p35126526}

The properties of the MF3DMapView object provide the following
information and controls:

- [Define the viewpoint.]{#p35126528}
- [Set the background color of the three-dimensional view.]{#p35126529}
- [Adjust the speed at which the viewpoint changes, at the expense of
  visual quality.]{#p35126530}
- [Specify the speed at which the viewpoint travels a recorded flight
  path.]{#p35126531}
- [Set a flag specifying the presence or absence of visual
  \"fog.\"]{#p35126532}
- [Specify the color of visual \"fog.\"]{#p35126533}
- [Specify the field of view as an angle measured in
  degrees.]{#p35126534}
- [Provide access to viewing tools used to manually move the
  viewpoint.]{#p35126535}
- [Specify the raster layers viewed in the 3D view window.]{#p35126536}
- [Define the visual interaction of the layers in the 3D view
  window.]{#p35126537}
- [Specify whether the 3D scene is rendered as a surface of polygons or
  \"wire mesh.\"]{#p35126538}
- [Define the vertical exaggeration of the surface layer.]{#p35126539}
- [Provide a list of viewpoints used to define a recorded flight
  path.]{#p35126540}
- [Provide a scaling factor for the x and y dimensions of the 3D
  scene.]{#p35126541}

## Methods {#p35126542 .heading2 fragmentid="58763"}

- [[GetSelectedCell](getselectedcell.htm "GetSelectedCell Method (MF3DMapView - Keigan Grid)"){#h383549
  .jumptemplate target="_self"}]{#p35126543}
- [[GetSelectedPoint](getselectedpoint.htm "GetSelectedPoint Method (MF3DMapView - Keigan Grid)"){#h383550
  .jumptemplate target="_self"}]{#p35126544}
- [[GoHome](gohome.htm "GoHome Method (MF3DMapView - Keigan Grid)"){#h383551
  .jumptemplate target="_self"}]{#p35126545}
- [[HideFlag](hideflag.htm "HideFlag Method (MF3DMapView - Keigan Grid)"){#h383552
  .jumptemplate target="_self"}]{#p35126546}
- [[RenderFlightPath](renderflightpath.htm "RenderFlightPath Method (MF3DMapView - Keigan Grid)"){#h383553
  .jumptemplate target="_self"}]{#p35126547}
- [[Screenshot](screenshot.htm "ScreenShot Method (MF3DMapView - Keigan Grid)"){#h383554
  .jumptemplate target="_self"}]{#p35126548}
- [[UpdateView](updateview.htm "UpdateView Method (MF3DMapView - Keigan Grid)"){#h383555
  .jumptemplate target="_self"}]{#p35126549}

The methods of the MF3DMapView object provide the following information
and controls:

- [Return the value of a selected raster layer cell as either an MFCell
  or an MFPoint object.]{#p35126551}
- [Return to the initial viewpoint.]{#p35126552}
- [Remove from view the flag marking a queried cell.]{#p35126553}
- [Render on screen a sequence of viewpoints recorded as a flight
  path.]{#p35126554}
- [Record the current view of the 3D scene as an bitmap image
  file.]{#p35126555}
- [Refresh the 3D scene.]{#p35126556}

## Remarks {#p35126557 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
