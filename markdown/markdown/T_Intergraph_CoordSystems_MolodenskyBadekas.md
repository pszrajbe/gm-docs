::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # MolodenskyBadekas Class                                             |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [MolodenskyBadekas]{.selflink} object defines parameters for the
Molodensky-Badekas datum transformation model. The object also has an
empty
[IDisposable](https://docs.microsoft.com/dotnet/api/system.idisposable){target="_blank"}
interface implementation. That formerly active implementation will be
removed in a future release. Molodensky-Badekas has ten model
parameters. There are three geocentric shifts (see remarks), three
rotations, three values for the rotation origin point, and an overall
scale difference.
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Inheritance Hierarchy]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
[System[]{#LST2E0260B1_0}](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}

Object\
  [Intergraph.CoordSystems[]{#LST2E0260B1_1}]{.selflink}

MolodenskyBadekas\
:::

**Namespace:**
 [Intergraph.CoordSystems](N_Intergraph_CoordSystems.htm)\
**Assembly:**  Intergraph.CoordSystems (in Intergraph.CoordSystems.dll)
Version: 16.8

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Syntax]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::::::::::::: {#ID2RBSection .collapsibleSection}
::::::::::::::: codeSnippetContainer
::::::: codeSnippetContainerTabs
::: {#ID1EDCA_tab1 .codeSnippetContainerTab}
[C#](#){onclick="javascript:ChangeTab('ID1EDCA','cs','1','4');return false;"}
:::

::: {#ID1EDCA_tab2 .codeSnippetContainerTab}
[VB](#){onclick="javascript:ChangeTab('ID1EDCA','vb','2','4');return false;"}
:::

::: {#ID1EDCA_tab3 .codeSnippetContainerTab}
[C++](#){onclick="javascript:ChangeTab('ID1EDCA','cpp','3','4');return false;"}
:::

::: {#ID1EDCA_tab4 .codeSnippetContainerTab}
[F#](#){onclick="javascript:ChangeTab('ID1EDCA','fs','4','4');return false;"}
:::
:::::::

::::::::: codeSnippetContainerCodeContainer
:::: codeSnippetToolBar
::: codeSnippetToolBarText
[Copy](# "Copy"){#ID1EDCA_copyCode .copyCodeSnippet
onclick="javascript:CopyToClipboard('ID1EDCA');return false;"}
:::
::::

::: {#ID1EDCA_code_Div1 .codeSnippetContainerCode style="display: block"}
``` {xml:space="preserve"}
public sealed class MolodenskyBadekas : IDisposable
```
:::

::: {#ID1EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public NotInheritable Class MolodenskyBadekas
    Implements IDisposable
```
:::

::: {#ID1EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public ref class MolodenskyBadekas sealed : IDisposable
```
:::

::: {#ID1EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
[<SealedAttribute>]
type MolodenskyBadekas =  
    class
        interface IDisposable
    end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [MolodenskyBadekas]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
|                                                       | Name                                                                               | Description           |
+=======================================================+====================================================================================+=======================+
| ![Public                                              | [DeltaScale](P_Intergraph_CoordSystems_MolodenskyBadekas_DeltaScale.htm)           | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Sets or returns the   |
|                                                       |                                                                                    | difference in scale   |
|                                                       |                                                                                    | between the initial   |
|                                                       |                                                                                    | Cartesian geocentric  |
|                                                       |                                                                                    | coordinate system and |
|                                                       |                                                                                    | the resultant         |
|                                                       |                                                                                    | Cartesian geocentric  |
|                                                       |                                                                                    | system.               |
|                                                       |                                                                                    | :::                   |
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaX](P_Intergraph_CoordSystems_MolodenskyBadekas_DeltaX.htm)                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Sets or returns the   |
|                                                       |                                                                                    | X-axis translation    |
|                                                       |                                                                                    | between the rotation  |
|                                                       |                                                                                    | origin (which is      |
|                                                       |                                                                                    | relative to the       |
|                                                       |                                                                                    | source system         |
|                                                       |                                                                                    | geocentric origin)    |
|                                                       |                                                                                    | and the destination   |
|                                                       |                                                                                    | system geocentric     |
|                                                       |                                                                                    | origin.               |
|                                                       |                                                                                    | :::                   |
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaY](P_Intergraph_CoordSystems_MolodenskyBadekas_DeltaY.htm)                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Sets or returns the   |
|                                                       |                                                                                    | Y-axis translation    |
|                                                       |                                                                                    | between the rotation  |
|                                                       |                                                                                    | origin (which is      |
|                                                       |                                                                                    | relative to the       |
|                                                       |                                                                                    | source system         |
|                                                       |                                                                                    | geocentric origin)    |
|                                                       |                                                                                    | and the destination   |
|                                                       |                                                                                    | system geocentric     |
|                                                       |                                                                                    | origin.               |
|                                                       |                                                                                    | :::                   |
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [DeltaZ](P_Intergraph_CoordSystems_MolodenskyBadekas_DeltaZ.htm)                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Sets or returns the   |
|                                                       |                                                                                    | Z-axis translation    |
|                                                       |                                                                                    | between the rotation  |
|                                                       |                                                                                    | origin (which is      |
|                                                       |                                                                                    | relative to the       |
|                                                       |                                                                                    | source system         |
|                                                       |                                                                                    | geocentric origin)    |
|                                                       |                                                                                    | and the destination   |
|                                                       |                                                                                    | system geocentric     |
|                                                       |                                                                                    | origin.               |
|                                                       |                                                                                    | :::                   |
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [OmegaX](P_Intergraph_CoordSystems_MolodenskyBadekas_OmegaX.htm)                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Sets or returns the   |
|                                                       |                                                                                    | Euler Angle of        |
|                                                       |                                                                                    | rotation about the    |
|                                                       |                                                                                    | X-axis applied at the |
|                                                       |                                                                                    | rotation origin       |
|                                                       |                                                                                    | point.                |
|                                                       |                                                                                    | :::                   |
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [OmegaY](P_Intergraph_CoordSystems_MolodenskyBadekas_OmegaY.htm)                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Sets or returns the   |
|                                                       |                                                                                    | Euler Angle of        |
|                                                       |                                                                                    | rotation about the    |
|                                                       |                                                                                    | Y-axis applied at the |
|                                                       |                                                                                    | rotation origin       |
|                                                       |                                                                                    | point.                |
|                                                       |                                                                                    | :::                   |
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [OmegaZ](P_Intergraph_CoordSystems_MolodenskyBadekas_OmegaZ.htm)                   | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Sets or returns the   |
|                                                       |                                                                                    | Euler Angle of        |
|                                                       |                                                                                    | rotation about the    |
|                                                       |                                                                                    | Z-axis applied at the |
|                                                       |                                                                                    | rotation origin       |
|                                                       |                                                                                    | point.                |
|                                                       |                                                                                    | :::                   |
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [RotationOriginX](P_Intergraph_CoordSystems_MolodenskyBadekas_RotationOriginX.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Sets or returns the X |
|                                                       |                                                                                    | coordinate for the    |
|                                                       |                                                                                    | rotation origin       |
|                                                       |                                                                                    | point, relative to    |
|                                                       |                                                                                    | the source system     |
|                                                       |                                                                                    | origin.               |
|                                                       |                                                                                    | :::                   |
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [RotationOriginY](P_Intergraph_CoordSystems_MolodenskyBadekas_RotationOriginY.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Sets or returns the Y |
|                                                       |                                                                                    | coordinate for the    |
|                                                       |                                                                                    | rotation origin       |
|                                                       |                                                                                    | point, relative to    |
|                                                       |                                                                                    | the source system     |
|                                                       |                                                                                    | origin.               |
|                                                       |                                                                                    | :::                   |
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+
| ![Public                                              | [RotationOriginZ](P_Intergraph_CoordSystems_MolodenskyBadekas_RotationOriginZ.htm) | ::: summary           |
| property](../icons/pubproperty.gif "Public property") |                                                                                    | Sets or returns the Z |
|                                                       |                                                                                    | coordinate for the    |
|                                                       |                                                                                    | rotation origin       |
|                                                       |                                                                                    | point, relative to    |
|                                                       |                                                                                    | the source system     |
|                                                       |                                                                                    | origin.               |
|                                                       |                                                                                    | :::                   |
+-------------------------------------------------------+------------------------------------------------------------------------------------+-----------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID4RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

::: {#ID4RBSection .collapsibleSection}
Rotation parameters published for the Coordinate Frame Rotation variant
of this transformation as defined in the OGP Geomatics Guidance Note 7.2
may be used with the Molodensky-Badekas datum transformation model after
conversion into the appropriate units. Rotation parameters published for
the Position Vector variant of this transformation as defined in the
same document may be used by conversion into the appropriate units and
reversing the signs of the three rotations.

Regarding the Shifts (DeltaX/Y/Z) and Rotation Origin, there are two
commonly referenced formulae with differing definitions. The
implementation here derives from the (U.S.) National
Geospatial-Intelligence Agency formula (
http://earth-info.nga.mil/GandG/coordsys/datums/molodensky.html ) which
defines the shifts as a translation between the rotation origin (which
is relative to source system origin) and the destination system origin.
In contrast, OGP Guidance Note 7.2 defines the shifts as a translation
between source system origin and destination system origin. Thus when
given parameters in the Guidance Note 7.2 formula, to use them here you
should add each rotation origin coordinate to the corresponding shift to
obtain the shift parameter values (and then use the rotation origin
values un-altered as the separate rotation origin parameters).

A [MolodenskyBadekas]{.selflink} object reference is always obtained
from the
[DatumTransformation](T_Intergraph_CoordSystems_DatumTransformation.htm)
object\'s
[MolodenskyBadekas](P_Intergraph_CoordSystems_DatumTransformation_MolodenskyBadekas.htm)
property.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID5RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID5RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID5RB', event)"
tabindex="0"}
:::

:::: {#ID5RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
