::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IUnitAndFormatSpec Interface                                        |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IUnitAndFormatSpec]{.selflink} interface defines properties and
methods for storing units and formatting information and for formatting
and parsing value and point strings. This interface also defines a
[Change](E_Intergraph_CoordSystems_IUnitAndFormatSpec_Change.htm) event
that implementing objects use to notify listeners of changes to the
properties defined by the interface.
:::

**Namespace:**
 [Intergraph.CoordSystems](N_Intergraph_CoordSystems.htm)\
**Assembly:**  Intergraph.CoordSystems (in Intergraph.CoordSystems.dll)
Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID1RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID1RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID1RB', event)"
tabindex="0"}
:::

:::::::::::::::: {#ID1RBSection .collapsibleSection}
::::::::::::::: codeSnippetContainer
::::::: codeSnippetContainerTabs
::: {#ID0EDCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID0EDCA','cs','1','4');return false;"}
:::

::: {#ID0EDCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID0EDCA','vb','2','4');return false;"}
:::

::: {#ID0EDCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID0EDCA','cpp','3','4');return false;"}
:::

::: {#ID0EDCA_tab4 .codeSnippetContainerTab}
[F#](#){onclick="javascript:ChangeTab('ID0EDCA','fs','4','4');return false;"}
:::
:::::::

::::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID0EDCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID0EDCA');return false;"}
:::
::::

::: {#ID0EDCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
public interface IUnitAndFormatSpec
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IUnitAndFormatSpec
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IUnitAndFormatSpec
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IUnitAndFormatSpec =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IUnitAndFormatSpec]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
|                                                       | Name                                                                                                    | Description           |
+=======================================================+=========================================================================================================+=======================+
| ![Public                                              | [AnglePrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AnglePrecision.htm)                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying angles.    |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [AngleUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AngleUnit.htm)                                 | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying angles.    |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [AreaPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AreaPrecision.htm)                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying areas.     |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [AreaUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AreaUnit.htm)                                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying areas.     |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [AzimuthDirection](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthDirection.htm)                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | rotational direction  |
|                                                       |                                                                                                         | (clockwise or         |
|                                                       |                                                                                                         | counterclockwise) in  |
|                                                       |                                                                                                         | which azimuths are    |
|                                                       |                                                                                                         | reckoned.             |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [AzimuthPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthPrecision.htm)                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying azimuths.  |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [AzimuthStart](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthStart.htm)                           | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | starting reference    |
|                                                       |                                                                                                         | position (North,      |
|                                                       |                                                                                                         | South, East, or West) |
|                                                       |                                                                                                         | for azimuths.         |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [AzimuthUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_AzimuthUnit.htm)                             | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying azimuths.  |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [BearingPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_BearingPrecision.htm)                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying bearings.  |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [BearingUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_BearingUnit.htm)                             | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying bearings.  |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DistancePrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_DistancePrecision.htm)                 | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying general    |
|                                                       |                                                                                                         | distances.            |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DistanceUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_DistanceUnit.htm)                           | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying general    |
|                                                       |                                                                                                         | distances.            |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [GeocentricPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeocentricPrecision.htm)             | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying geocentric |
|                                                       |                                                                                                         | X, Y, Z coordinates.  |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [GeocentricUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeocentricUnit.htm)                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying geocentric |
|                                                       |                                                                                                         | X, Y, and Z           |
|                                                       |                                                                                                         | coordinates.          |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [GeogCoordOrder](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeogCoordOrder.htm)                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default order for     |
|                                                       |                                                                                                         | entering and          |
|                                                       |                                                                                                         | displaying geographic |
|                                                       |                                                                                                         | coordinates.          |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [GeogHemiOption](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeogHemiOption.htm)                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | geographic hemisphere |
|                                                       |                                                                                                         | option used in        |
|                                                       |                                                                                                         | formatting and        |
|                                                       |                                                                                                         | parsing geographic    |
|                                                       |                                                                                                         | values and point      |
|                                                       |                                                                                                         | strings.              |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [GeographicPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeographicPrecision.htm)             | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying geographic |
|                                                       |                                                                                                         | longitude and         |
|                                                       |                                                                                                         | latitude coordinates. |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [GeographicUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeographicUnit.htm)                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying geographic |
|                                                       |                                                                                                         | longitude and         |
|                                                       |                                                                                                         | latitude coordinates. |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [HeightDisplayOption](P_Intergraph_CoordSystems_IUnitAndFormatSpec_HeightDisplayOption.htm)             | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | option controlling    |
|                                                       |                                                                                                         | whether to include    |
|                                                       |                                                                                                         | heights when          |
|                                                       |                                                                                                         | formatting geographic |
|                                                       |                                                                                                         | and projection point  |
|                                                       |                                                                                                         | strings for output.   |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [HeightPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_HeightPrecision.htm)                     | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | entering and          |
|                                                       |                                                                                                         | displaying heights.   |
|                                                       |                                                                                                         | Heights include the   |
|                                                       |                                                                                                         | third dimension for   |
|                                                       |                                                                                                         | geographic            |
|                                                       |                                                                                                         | coordinates and       |
|                                                       |                                                                                                         | projected             |
|                                                       |                                                                                                         | coordinates, except   |
|                                                       |                                                                                                         | Local Space           |
|                                                       |                                                                                                         | Rectangular.          |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [HeightUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_HeightUnit.htm)                               | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying heights.   |
|                                                       |                                                                                                         | Heights include the   |
|                                                       |                                                                                                         | third dimension for   |
|                                                       |                                                                                                         | geographic            |
|                                                       |                                                                                                         | coordinates and       |
|                                                       |                                                                                                         | projected             |
|                                                       |                                                                                                         | coordinates, except   |
|                                                       |                                                                                                         | Local Space           |
|                                                       |                                                                                                         | Rectangular.          |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [MeasurementReferenceSpace](P_Intergraph_CoordSystems_IUnitAndFormatSpec_MeasurementReferenceSpace.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | active reference      |
|                                                       |                                                                                                         | space used for        |
|                                                       |                                                                                                         | performing            |
|                                                       |                                                                                                         | measurements.         |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [PaperAreaPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperAreaPrecision.htm)               | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying paper      |
|                                                       |                                                                                                         | areas.                |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [PaperAreaUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperAreaUnit.htm)                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying paper      |
|                                                       |                                                                                                         | areas.                |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [PaperDistancePrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperDistancePrecision.htm)       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | entering and          |
|                                                       |                                                                                                         | displaying paper      |
|                                                       |                                                                                                         | distances.            |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [PaperDistanceUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperDistanceUnit.htm)                 | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying paper      |
|                                                       |                                                                                                         | distances.            |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [PaperHeightPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperHeightPrecision.htm)           | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying paper      |
|                                                       |                                                                                                         | heights.              |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [PaperHeightUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperHeightUnit.htm)                     | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying paper      |
|                                                       |                                                                                                         | heights.              |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [PaperPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperPrecision.htm)                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying paper X    |
|                                                       |                                                                                                         | and Y coordinates.    |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [PaperUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_PaperUnit.htm)                                 | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying paper X    |
|                                                       |                                                                                                         | and Y coordinates.    |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ProjectionPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_ProjectionPrecision.htm)             | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying projection |
|                                                       |                                                                                                         | X and Y coordinates.  |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ProjectionUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_ProjectionUnit.htm)                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying projection |
|                                                       |                                                                                                         | X and Y coordinates.  |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ProjQuadrantOption](P_Intergraph_CoordSystems_IUnitAndFormatSpec_ProjQuadrantOption.htm)               | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | option controlling    |
|                                                       |                                                                                                         | the directions and    |
|                                                       |                                                                                                         | signs of the          |
|                                                       |                                                                                                         | projection's X and Y  |
|                                                       |                                                                                                         | axes used in          |
|                                                       |                                                                                                         | formatting and        |
|                                                       |                                                                                                         | parsing projected     |
|                                                       |                                                                                                         | coordinate value and  |
|                                                       |                                                                                                         | point strings.        |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [TimePrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_TimePrecision.htm)                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying time.      |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [TimeUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_TimeUnit.htm)                                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying time       |
|                                                       |                                                                                                         | values.               |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [VolumePrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_VolumePrecision.htm)                     | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying volumes.   |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [VolumeUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_VolumeUnit.htm)                               | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying volumes.   |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ZHeightPrecision](P_Intergraph_CoordSystems_IUnitAndFormatSpec_ZHeightPrecision.htm)                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default precision for |
|                                                       |                                                                                                         | displaying Local      |
|                                                       |                                                                                                         | Space Rectangular Z   |
|                                                       |                                                                                                         | coordinates.          |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ZHeightUnit](P_Intergraph_CoordSystems_IUnitAndFormatSpec_ZHeightUnit.htm)                             | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                         | Sets or returns the   |
|                                                       |                                                                                                         | default unit string   |
|                                                       |                                                                                                         | for entering and      |
|                                                       |                                                                                                         | displaying Local      |
|                                                       |                                                                                                         | Space Rectangular Z   |
|                                                       |                                                                                                         | coordinates.          |
|                                                       |                                                                                                         | :::                   |
+-------------------------------------------------------+---------------------------------------------------------------------------------------------------------+-----------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Methods]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+
|                                                 | Name                                                                                        | Description           |
+=================================================+=============================================================================================+=======================+
| ![Public                                        | [FormatPointString](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatPointString.htm)     | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                             | Formats a specified   |
|                                                 |                                                                                             | point to produce a    |
|                                                 |                                                                                             | point string. This    |
|                                                 |                                                                                             | point string is       |
|                                                 |                                                                                             | expressed in the      |
|                                                 |                                                                                             | correct unit type(s)  |
|                                                 |                                                                                             | for the given point   |
|                                                 |                                                                                             | type.                 |
|                                                 |                                                                                             | :::                   |
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                        | [FormatValueString](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatValueString.htm)     | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                             | Formats the given     |
|                                                 |                                                                                             | value to produce a    |
|                                                 |                                                                                             | value string. This    |
|                                                 |                                                                                             | value string is       |
|                                                 |                                                                                             | expressed in the      |
|                                                 |                                                                                             | correct unit type for |
|                                                 |                                                                                             | the given value type. |
|                                                 |                                                                                             | :::                   |
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                        | [GetPointDescription](M_Intergraph_CoordSystems_IUnitAndFormatSpec_GetPointDescription.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                             | Builds a point        |
|                                                 |                                                                                             | description string    |
|                                                 |                                                                                             | describing the units  |
|                                                 |                                                                                             | and format            |
|                                                 |                                                                                             | specification of a    |
|                                                 |                                                                                             | particular point      |
|                                                 |                                                                                             | type.                 |
|                                                 |                                                                                             | :::                   |
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                        | [ParsePointString](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParsePointString.htm)       | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                             | Parses the given      |
|                                                 |                                                                                             | point string to       |
|                                                 |                                                                                             | produce a point in    |
|                                                 |                                                                                             | computational base    |
|                                                 |                                                                                             | units. This method    |
|                                                 |                                                                                             | assumes that the      |
|                                                 |                                                                                             | point string is       |
|                                                 |                                                                                             | expressed in the      |
|                                                 |                                                                                             | correct unit type(s)  |
|                                                 |                                                                                             | for the given point   |
|                                                 |                                                                                             | type.                 |
|                                                 |                                                                                             | :::                   |
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                        | [ParseValueString](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParseValueString.htm)       | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                             | Parses the given      |
|                                                 |                                                                                             | value string to       |
|                                                 |                                                                                             | produce a             |
|                                                 |                                                                                             | computational base    |
|                                                 |                                                                                             | value. This method    |
|                                                 |                                                                                             | assumes that the      |
|                                                 |                                                                                             | value string is       |
|                                                 |                                                                                             | expressed in the      |
|                                                 |                                                                                             | correct unit type for |
|                                                 |                                                                                             | the type returned.    |
|                                                 |                                                                                             | :::                   |
+-------------------------------------------------+---------------------------------------------------------------------------------------------+-----------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID4RBToggle
.collapseToggle}Events]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

::: {#ID4RBSection .collapsibleSection}
+----------------------------------------------+-------------------------------------------------------------------+---------------------------------+
|                                              | Name                                                              | Description                     |
+==============================================+===================================================================+=================================+
| ![Public                                     | [Change](E_Intergraph_CoordSystems_IUnitAndFormatSpec_Change.htm) | ::: summary                     |
| event](../icons/pubevent.gif "Public event") |                                                                   | The Change event fires when any |
|                                              |                                                                   | of the properties defined by    |
|                                              |                                                                   | the                             |
|                                              |                                                                   | [IUnitAndFormatSpec]{.selflink} |
|                                              |                                                                   | interface are changed.          |
|                                              |                                                                   | :::                             |
+----------------------------------------------+-------------------------------------------------------------------+---------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID5RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID5RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID5RB', event)"
tabindex="0"}
:::

::: {#ID5RBSection .collapsibleSection}
A value string is a string representing a single quantity like distance,
area, or longitude. A point string is a string representing a set of two
or more coordinates representing a single point.

The methods for the [IUnitAndFormatSpec]{.selflink} interface that
format or parse strings use values without an appended units alias. For
example, if a projected point string value contains X, Y, and height, it
is presented as \"10, 20, 5\"; however, the selected default units \"m,
m, ft\" are not included in the string presentation. Instead, separate
properties contain the default units aliases for projection coordinates
and height values.

Point and value strings use a specific unit type and its associated
precision for parsing and formatting. Precision is the number of digits
displayed to the right of the decimal point. Additionally, other
parameters can affect the formatting and parsing of certain point and
value strings. For example, geographic coordinates use the geographic
order and hemisphere designation for formatting and parsing operations.
This functionality is used to support various units and formatting
needs, such as the specification of parameters for a projection
algorithm, or a coordinate readout in a particular reference space.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID6RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID6RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID6RB', event)"
tabindex="0"}
:::

:::: {#ID6RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
