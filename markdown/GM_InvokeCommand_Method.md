# InvokeCommand Method

### Description

The **InvokeCommand** method takes a command *progID*, converts it to
the appropriate *cmdID*, and starts the command. See the **Remarks** for
restrictions that apply to using this method.

### Syntax

object.**InvokeCommand(*progID*)**

### Elements

**object**

Required. The **Application** object.

**progID**

***I/O***: Input ***R/O:*** Required ***DataType:*** BSTR\
***Description:*** The programmatic identifier for the command to be
invoked.

### Remarks

The **InvokeCommand** method can be used only with the GeoMedia commands
that are listed below. In addition, you can use this method with custom
commands. The custom commands can be installed either as user commands
or as application commands. However, the commands must be modeless
(modal commands cannot be invoked with this command), and the commands
must be enabled (that is, they must meet the enabling conditions
specified for the command).

GeoMediaCommand.NullCmd\
GeoMediaCommand.NewGeoWorkspace\
GeoMediaCommand.OpenGeoWorkspace\
GeoMediaCommand.SaveGeoWorkspace\
GeoMediaCommand.NewConnection\
GeoMediaCommand.EditConnection\
GeoMediaCommand.Options\
GeoMediaCommand.InsertFeature\
GeoMediaCommand.WebBrowser\
GeoMediaCommand.CircularFence\
GeoMediaCommand.PolygonalFence\
GeoMediaCommand.RectangularFence\
GeoMediaCommand.MapNWArrow\
