::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  UnitAndFormatSpec[]{#LST850D26CE_0}
  IUnitAndFormatSpec[]{#LST850D26CE_1}
  GetPointDescription Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Builds a point description string describing the units and format
specification of a particular point type.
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
string IUnitAndFormatSpec.GetPointDescription(
    CSPointStringConstants pointStringType,
    CSDescriptionConstants descriptionType
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Function GetPointDescription ( 
    pointStringType As CSPointStringConstants,
    descriptionType As CSDescriptionConstants
) As String Implements IUnitAndFormatSpec.GetPointDescription
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual String^ GetPointDescription(
    CSPointStringConstants pointStringType, 
    CSDescriptionConstants descriptionType
) sealed = IUnitAndFormatSpec::GetPointDescription
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract GetPointDescription : 
        pointStringType : CSPointStringConstants * 
        descriptionType : CSDescriptionConstants -> string 
private override GetPointDescription : 
        pointStringType : CSPointStringConstants * 
        descriptionType : CSDescriptionConstants -> string 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[pointStringType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST850D26CE_2}](T_Intergraph_CoordSystems_CSPointStringConstants.htm)
    CSPointStringConstants\
    Type of point string for which an overall description string is
    being returned. Range includes all valid
    [CSPointStringConstants](T_Intergraph_CoordSystems_CSPointStringConstants.htm)
    values.

[descriptionType]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST850D26CE_3}](T_Intergraph_CoordSystems_CSDescriptionConstants.htm)
    CSDescriptionConstants\
    Specifies whether to describe a point as it is accepted as input or
    as it displays on output. Range includes all valid
    [CSDescriptionConstants](T_Intergraph_CoordSystems_CSDescriptionConstants.htm)
    values.

#### Return Value {#return-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}\
The point description string.

#### Implements {#implements .subHeading}

[IUnitAndFormatSpec[]{#LST850D26CE_4}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_GetPointDescription.htm)

GetPointDescription(CSPointStringConstants, CSDescriptionConstants)\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The **GetPointDescription** method combines the results of other
options, such as the
[HeightDisplayOption](P_Intergraph_CoordSystems_IUnitAndFormatSpec_HeightDisplayOption.htm),
[GeogCoordOrder](P_Intergraph_CoordSystems_IUnitAndFormatSpec_GeogCoordOrder.htm),
and properties for default units, into one description of the specified
point type. For example, the description string for a geographic point
string might be \"Lat, Lon (d:m:s), Hgt (m)\".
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
[UnitAndFormatSpec
Class](T_Intergraph_CoordSystems_UnitAndFormatSpec.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST850D26CE_5}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_FormatPointString.htm)

FormatPointString(CSPointStringConstants, Double, Double, Double)
:::

::: seeAlsoStyle
[IUnitAndFormatSpec[]{#LST850D26CE_6}](M_Intergraph_CoordSystems_IUnitAndFormatSpec_ParsePointString.htm)

ParsePointString(CSPointStringConstants, String,
Double[]{#LST850D26CE_7}

, Double[]{#LST850D26CE_8}

, Double[]{#LST850D26CE_9}

)
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
