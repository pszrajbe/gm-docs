::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

:::::::::::::::::::::::::::: pageBody
::::::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  LeastSquares[]{#LST413FC337_0}
  ILeastSquares[]{#LST413FC337_1}
  ModelTypeString Property

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Sets or returns the least squares model type using a character string
from a standard list of least squares model type names.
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
string ILeastSquares.ModelTypeString { get; set; }
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Property ModelTypeString As String
    Implements ILeastSquares.ModelTypeString
    Get
    Set
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual property String^ ModelTypeString {
    String^ get () sealed = ILeastSquares::ModelTypeString::get;
    void set (String^ value) sealed = ILeastSquares::ModelTypeString::set;
}
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract ModelTypeString : string with get, set
private override ModelTypeString : string with get, set
```
:::
:::::::::
:::::::::::::::

#### Property Value {#property-value .subHeading}

Type: [String](https://docs.microsoft.com/dotnet/api/system.string){target="_blank"}

#### Implements {#implements .subHeading}

[ILeastSquares[]{#LST413FC337_2}](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeString.htm)

ModelTypeString\
::::::::::::::::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID2RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

::: {#ID2RBSection .collapsibleSection}
The
[LeastSquaresModelTypeStrings](P_Intergraph_CoordSystems_ILeastSquares_LeastSquaresModelTypeStrings.htm)
property may be used to obtain a collection that enumerates the standard
list.

Changing the value of the **ModelTypeString** property causes the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
to mark itself as needing to recalculate the transformation. When the
[ILeastSquares](T_Intergraph_CoordSystems_ILeastSquares.htm) interface
is in this need-to-calculate state, users cannot obtain statistics (such
as residual data) or transform points until the situation has been
rectified by calling the
[CalculateTransformation[]{#LST413FC337_3}](M_Intergraph_CoordSystems_ILeastSquares_CalculateTransformation.htm)

method.

Changing the model type may have other effects, such as changing the
minimum number of control points needed or introducing the need to set
the [Degree](P_Intergraph_CoordSystems_ILeastSquares_Degree.htm)
property, for example.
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
[LeastSquares Class](T_Intergraph_CoordSystems_LeastSquares.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST413FC337_4}](P_Intergraph_CoordSystems_ILeastSquares_LeastSquaresModelTypeStrings.htm)

LeastSquaresModelTypeStrings
:::

::: seeAlsoStyle
[ILeastSquares[]{#LST413FC337_5}](P_Intergraph_CoordSystems_ILeastSquares_ModelTypeValue.htm)

ModelTypeValue
:::
:::::::
:::::::::::::::::::::::::::
::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
