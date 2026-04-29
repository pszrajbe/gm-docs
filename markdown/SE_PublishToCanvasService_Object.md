# PublishToCanvasService Object

### Description

The **PublishToCanvasService** object is used to instantiate and execute
drawing to a designated canvas. There are different canvases for
different data formats such as KML and SVG. If the canvas type is KML,
the service instantiates the KML canvas and then the KML canvas receives
all of the drawing instructions from the map display system.

**PublishToCanvasService** provides the following capabilities:

- lets you specify the target canvas which publishes the data.
- lets you specify the legend to be published, and the geographic range
  of the data to be published.
- instantiates the specified canvas to publish the data.
