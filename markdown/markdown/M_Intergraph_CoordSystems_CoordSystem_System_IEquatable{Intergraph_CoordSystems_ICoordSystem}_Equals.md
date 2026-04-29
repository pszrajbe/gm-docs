::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::: {#TopicContent .topicContent}
  -----------------------------------------------------------------------
  CoordSystem[]{#LST34B29FC1_0}
  IEquatable[]{#LST34B29FC1_1}
  ICoordSystem[]{#LST34B29FC1_2}
  []{#LST34B29FC1_3}
  Equals Method

  -----------------------------------------------------------------------

[]{.introStyle}

::: summary
Returns [true]{.code} if all properties of the coordinate system
described by the given
[ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) interface are
equal to the properties of the coordinate system implementing this
method.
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
bool IEquatable<ICoordSystem>.Equals(
    ICoordSystem other
)
```
:::

::: {#ID0EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Private Function Equals ( 
    other As ICoordSystem
) As Boolean Implements IEquatable(Of ICoordSystem).Equals
```
:::

::: {#ID0EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private:
virtual bool Equals(
    ICoordSystem^ other
) sealed = IEquatable<ICoordSystem^>::Equals
```
:::

::: {#ID0EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
private abstract Equals : 
        other : ICoordSystem -> bool 
private override Equals : 
        other : ICoordSystem -> bool 
```
:::
:::::::::
:::::::::::::::

#### Parameters {#parameters .subHeading}

[other]{.parameter}
:   Type: [Intergraph.CoordSystems[]{#LST34B29FC1_4}](T_Intergraph_CoordSystems_ICoordSystem.htm)
    ICoordSystem\
    The [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm)
    interface of the coordinate system with which to compare.

#### Return Value {#return-value .subHeading}

Type: [Boolean](https://docs.microsoft.com/dotnet/api/system.boolean){target="_blank"}\
Boolean [true]{.code} or [false]{.code}.

#### Implements {#implements .subHeading}

[IEquatable[]{#LST34B29FC1_5}](https://docs.microsoft.com/dotnet/api/system.iequatable-1.equals#system-iequatable-1-equals(-0)){target="_blank"}

T[]{#LST34B29FC1_6}

[]{#LST34B29FC1_7}

Equals(T)\
::::::::::::::::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID2RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID2RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID2RB', event)"
tabindex="0"}
:::

:::::: {#ID2RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[CoordSystem Class](T_Intergraph_CoordSystems_CoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::

::: seeAlsoStyle
[ICoordSystem[]{#LST34B29FC1_8}](M_Intergraph_CoordSystems_ICoordSystem_IsEssentiallyIdentical.htm)

IsEssentiallyIdentical(ICoordSystem)
:::
::::::
::::::::::::::::::::::::
:::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
