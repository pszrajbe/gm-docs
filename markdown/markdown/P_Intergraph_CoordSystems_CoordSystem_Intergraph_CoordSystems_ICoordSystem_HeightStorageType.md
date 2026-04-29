::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST78D9177A_0}
  ICoordSystem[]{#LST78D9177A_1}
  HeightStorageType Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns the storage of heights (sometimes called elevations) when the
base storage bond has been defined to bind storage to either the
projected or geographic reference space. When the base storage bond has
been defined to bind storage to the geocentric reference space this
property is not directly descriptive of storage coordinates, but instead
describes the height type for geographic coordinates derived from the
storage coordinates.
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
CSHeightStorageConstants ICoordSystem.HeightStorageType { get; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private ReadOnly Property HeightStorageType As CSHeightStorageConstants
    Implements ICoordSystem.HeightStorageType
    Get
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property CSHeightStorageConstants HeightStorageType {
    CSHeightStorageConstants get () sealed = ICoordSystem::HeightStorageType::get;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract HeightStorageType : CSHeightStorageConstants with get
private override HeightStorageType : CSHeightStorageConstants with get
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [CSHeightStorageConstants](T_Intergraph_CoordSystems_CSHeightStorageConstants.htm)

#### Implements {#implements .subHeading}

[ICoordSystem[]{#LST78D9177A_2}](P_Intergraph_CoordSystems_ICoordSystem_HeightStorageType.htm)

HeightStorageType\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The **HeightStorageType** is derived from the vertical datum specified
using the [IGeogSpace](T_Intergraph_CoordSystems_IGeogSpace.htm)
interface accessed from the
[IRefSpaceMgr](T_Intergraph_CoordSystems_IRefSpaceMgr.htm) interface
accessed from this
[ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) interface.

The height storage can be one of three types as follows:

- Orthometric - the reference for height values is an equipotential
  gravitational surface such as a geoid model or leveling network. All
  vertical datum values other than [csvdEllipsoid]{.code} and
  [csvdUnspecified]{.code} will produce this height storage type.
- Geometric - the reference for height values is the surface of the
  ellipsoid that is defined by the horizontal geodetic datum. Setting
  vertical datum to the [csvdEllipsoid]{.code} constant value produces
  this height storage type.
- Unspecified - the reference for height values is not specified.
  Setting vertical datum to the [csvdUnspecified]{.code} constant value
  produces this height storage type.

Setting the base storage type to geocentric causes the vertical datum
value to be set to [csvdEllipsoid]{.code} and thus the height storage
type becomes geometric. This is a strong suggestion for the appropriate
vertical datum setting; however, it may be changed if circumstances
dictate a different setting.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID3RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::::::: {#ID3RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IGeogSpace[]{#LST78D9177A_3}](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumValue.htm)

VerticalDatumValue
:::

::: seeAlsoStyle
[IGeogSpace[]{#LST78D9177A_4}](P_Intergraph_CoordSystems_IGeogSpace_VerticalDatumString.htm)

VerticalDatumString
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
