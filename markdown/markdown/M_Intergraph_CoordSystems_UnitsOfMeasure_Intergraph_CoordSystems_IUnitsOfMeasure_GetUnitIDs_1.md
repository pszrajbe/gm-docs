::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitsOfMeasure[]{#LST614E7B6A_0}
  IUnitsOfMeasure[]{#LST614E7B6A_1}
  GetUnitIDs Method (UnitTypeConstants, CSUnitConstants)

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns an array of unit identification numbers that are applicable for
a specified unit category. This method from the overloaded set of
**GetUnitIDs** methods uses a filter to restrict the UnitID values
returned in the output array.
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
int[] IUnitsOfMeasure.GetUnitIDs(
    UnitTypeConstants unitType,
    CSUnitConstants filter
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Function GetUnitIDs ( 
    unitType As UnitTypeConstants,
    filter As CSUnitConstants
) As Integer() Implements IUnitsOfMeasure.GetUnitIDs
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual array<int>^ GetUnitIDs(
    UnitTypeConstants unitType, 
    CSUnitConstants filter
) sealed = IUnitsOfMeasure::GetUnitIDs
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GetUnitIDs : 
        unitType : UnitTypeConstants * 
        filter : CSUnitConstants -> int[] 
private override GetUnitIDs : 
        unitType : UnitTypeConstants * 
        filter : CSUnitConstants -> int[] 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[unitType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST614E7B6A_2}](T_Intergraph_CoordSystems_UnitTypeConstants.htm)
    UnitTypeConstants\
    The measurement category (type). Range includes all valid
    [UnitTypeConstants](T_Intergraph_CoordSystems_UnitTypeConstants.htm)
    values.

[filter]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST614E7B6A_3}](T_Intergraph_CoordSystems_CSUnitConstants.htm)
    CSUnitConstants\
    The kind of units desired within the specified category.

#### Return Value {#return-value .subHeading}

Type: []{#LST614E7B6A_4}

[Int32](https://docs.microsoft.com/dotnet/api/system.int32){target="_blank"}[]{#LST614E7B6A_5}

\
An array of unitID values for the specified unit category and filter.

#### Implements {#implements .subHeading}

[IUnitsOfMeasure[]{#LST614E7B6A_6}](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs_1.htm)

GetUnitIDs(UnitTypeConstants, CSUnitConstants)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The **filter** parameter is required to be appropriate to the given
**unitType** parameter. For example, you would not use an \"area\" type
filter (such as [csuPaperArea]{.code}) with a \"distance\" type unit
([igUnitDistance]{.code}). A practical example of using a filter would
be to use the [igUnitDistance ]{.code}**unitType** with the
[csuPaperDistance ]{.code}**filter** to request a collection of linear
units that is filtered so that only those commonly used for paper units
are included in the returned collection.

The returned array\'s
[Length](https://docs.microsoft.com/dotnet/api/system.array.length#system-array-length){target="_blank"}
property returns the total number of units applicable to the unit
category. UnitID values may be translated to unit name strings using
this interface\'s
[GetUnitName(Int32)](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitName.htm)
method.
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
[UnitsOfMeasure Class](T_Intergraph_CoordSystems_UnitsOfMeasure.htm)
:::

::: seeAlsoStyle
[GetUnitIDs
Overload](Overload_Intergraph_CoordSystems_UnitsOfMeasure_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitsOfMeasure[]{#LST614E7B6A_7}](M_Intergraph_CoordSystems_IUnitsOfMeasure_GetUnitIDs.htm)

GetUnitIDs(UnitTypeConstants)
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
