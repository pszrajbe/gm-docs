::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IStandardMolodensky Interface                                       |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [IStandardMolodensky]{.selflink} interface defines parameters for
the Standard Molodensky datum transformation model. The Standard
Molodensky model defines three translations between respective
geocentric systems and other parameters that may be needed to define the
differences between the reference ellipsoids of the geodetic datums.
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
public interface IStandardMolodensky
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Interface IStandardMolodensky
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public interface class IStandardMolodensky
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type IStandardMolodensky =  interface end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [IStandardMolodensky]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
|                                                       | Name                                                                                                                     | Description           |
+=======================================================+==========================================================================================================================+=======================+
| ![Public                                              | [DeltaEquatorialRadius](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaEquatorialRadius.htm)                         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | difference between    |
|                                                       |                                                                                                                          | the equatorial radius |
|                                                       |                                                                                                                          | of the forward output |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | and the equatorial    |
|                                                       |                                                                                                                          | radius of the forward |
|                                                       |                                                                                                                          | input reference       |
|                                                       |                                                                                                                          | ellipsoid for the     |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation.       |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaFlattening](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaFlattening.htm)                                     | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | difference between    |
|                                                       |                                                                                                                          | the flattening of the |
|                                                       |                                                                                                                          | forward output        |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | and the flattening of |
|                                                       |                                                                                                                          | the forward input     |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | for the Standard      |
|                                                       |                                                                                                                          | Molodensky            |
|                                                       |                                                                                                                          | transformation.       |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaX](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaX.htm)                                                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | geocentric X shift    |
|                                                       |                                                                                                                          | between the centers   |
|                                                       |                                                                                                                          | of the forward input  |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | and the forward       |
|                                                       |                                                                                                                          | output reference      |
|                                                       |                                                                                                                          | ellipsoid for the     |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation.       |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaY](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaY.htm)                                                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | geocentric Y shift    |
|                                                       |                                                                                                                          | between the centers   |
|                                                       |                                                                                                                          | of the forward input  |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | and the forward       |
|                                                       |                                                                                                                          | output reference      |
|                                                       |                                                                                                                          | ellipsoid for the     |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation.       |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaZ](P_Intergraph_CoordSystems_IStandardMolodensky_DeltaZ.htm)                                                       | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | geocentric Z shift    |
|                                                       |                                                                                                                          | between the centers   |
|                                                       |                                                                                                                          | of the forward input  |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | and the forward       |
|                                                       |                                                                                                                          | output reference      |
|                                                       |                                                                                                                          | ellipsoid for the     |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation.       |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [EllipsoidStrings](P_Intergraph_CoordSystems_IStandardMolodensky_EllipsoidStrings.htm)                                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Returns a collection  |
|                                                       |                                                                                                                          | that enumerates the   |
|                                                       |                                                                                                                          | list of available     |
|                                                       |                                                                                                                          | ellipsoid names.      |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ForwardInputSpaceEccentricity](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEccentricity.htm)         | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | eccentricity for the  |
|                                                       |                                                                                                                          | forward input space   |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | for the Standard      |
|                                                       |                                                                                                                          | Molodensky            |
|                                                       |                                                                                                                          | transformation. This  |
|                                                       |                                                                                                                          | property is unitless. |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ForwardInputSpaceEllipsoidString](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEllipsoidString.htm)   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation\'s     |
|                                                       |                                                                                                                          | forward input space   |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | using a character     |
|                                                       |                                                                                                                          | string from a         |
|                                                       |                                                                                                                          | standard list of      |
|                                                       |                                                                                                                          | ellipsoid character   |
|                                                       |                                                                                                                          | string names.         |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ForwardInputSpaceEllipsoidValue](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEllipsoidValue.htm)     | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation\'s     |
|                                                       |                                                                                                                          | forward input space   |
|                                                       |                                                                                                                          | reference ellipsoid   |
|                                                       |                                                                                                                          | using a predefined    |
|                                                       |                                                                                                                          | ellipsoid constant.   |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [ForwardInputSpaceEquatorialRadius](P_Intergraph_CoordSystems_IStandardMolodensky_ForwardInputSpaceEquatorialRadius.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                                                          | Sets or returns the   |
|                                                       |                                                                                                                          | equatorial radius for |
|                                                       |                                                                                                                          | the forward input     |
|                                                       |                                                                                                                          | space reference       |
|                                                       |                                                                                                                          | ellipsoid for the     |
|                                                       |                                                                                                                          | Standard Molodensky   |
|                                                       |                                                                                                                          | transformation. This  |
|                                                       |                                                                                                                          | property is always in |
|                                                       |                                                                                                                          | meters.               |
|                                                       |                                                                                                                          | :::                   |
+-------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
Parameters published for the Geocentric Translations transformation as
defined in the OGP Surveying and Positioning Guidance Note 7 may be used
with the Standard Molodensky datum transformation model after conversion
into the appropriate units.

Parameters published for the Local Geodetic Datum to WGS84 datum
transformation as defined in the U.S. National Geospatial-Intelligence
Agency (NGA) Technical Report 8350.2 may also be used with this model.

An [IStandardMolodensky]{.selflink} interface reference is always
obtained from the
[IDatumTransformation](T_Intergraph_CoordSystems_IDatumTransformation.htm)
interface\'s
[StandardMolodensky](P_Intergraph_CoordSystems_IDatumTransformation_StandardMolodensky.htm)
property.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID4RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

:::: {#ID4RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::
:::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
