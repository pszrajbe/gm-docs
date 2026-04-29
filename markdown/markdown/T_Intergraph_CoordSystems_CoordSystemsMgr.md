::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems API Reference
:::

::::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # CoordSystemsMgr Class                                               |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [CoordSystemsMgr]{.selflink} object implements the
[ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm)
interface to define transformation paths between a base coordinate
system and a set of alternate (typically different) coordinate systems.
The object also has an empty
[IDisposable](https://docs.microsoft.com/dotnet/api/system.idisposable){target="_blank"}
interface implementation. That formerly active implementation will be
removed in a future release.
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Inheritance Hierarchy]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
[System[]{#LSTD6B7AFF7_0}](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}

Object\
  [Intergraph.CoordSystems[]{#LSTD6B7AFF7_1}]{.selflink}

CoordSystemsMgr\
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
public sealed class CoordSystemsMgr : IDisposable, 
    ICoordSystemsMgr
```
:::

::: {#ID1EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public NotInheritable Class CoordSystemsMgr
    Implements IDisposable, ICoordSystemsMgr
```
:::

::: {#ID1EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public ref class CoordSystemsMgr sealed : IDisposable, 
    ICoordSystemsMgr
```
:::

::: {#ID1EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
[<SealedAttribute>]
type CoordSystemsMgr =  
    class
        interface IDisposable
        interface ICoordSystemsMgr
    end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [CoordSystemsMgr]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Constructors]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+-------------------------------------------------------------------------------------------+------------------------------+
|                                                 | Name                                                                                      | Description                  |
+=================================================+===========================================================================================+==============================+
| ![Public                                        | [CoordSystemsMgr[]{#LSTD6B7AFF7_2}](M_Intergraph_CoordSystems_CoordSystemsMgr__ctor.htm)  | ::: summary                  |
| method](../icons/pubmethod.gif "Public method") |                                                                                           | Creates a new coordinate     |
|                                                 |                                                                                           | systems manager containing a |
|                                                 |                                                                                           | base coordinate system       |
|                                                 |                                                                                           | object and an empty          |
|                                                 |                                                                                           | alternate coordinate system  |
|                                                 |                                                                                           | paths collection. The base   |
|                                                 |                                                                                           | coordinate system is defined |
|                                                 |                                                                                           | with default values.         |
|                                                 |                                                                                           | :::                          |
+-------------------------------------------------+-------------------------------------------------------------------------------------------+------------------------------+
| ![Public                                        | [CoordSystemsMgr(CoordSystemsMgr)](M_Intergraph_CoordSystems_CoordSystemsMgr__ctor_1.htm) | ::: summary                  |
| method](../icons/pubmethod.gif "Public method") |                                                                                           | This constructor requiring   |
|                                                 |                                                                                           | an interop object is public  |
|                                                 |                                                                                           | in order for Intergraph      |
|                                                 |                                                                                           | assemblies outside of the    |
|                                                 |                                                                                           | Coordinate Systems           |
|                                                 |                                                                                           | deliverable to be able to    |
|                                                 |                                                                                           | construct a                  |
|                                                 |                                                                                           | [CoordSystemsMgr]{.selflink} |
|                                                 |                                                                                           | object within their own API  |
|                                                 |                                                                                           | that may be built            |
|                                                 |                                                                                           | referencing the Coordinate   |
|                                                 |                                                                                           | Systems interop assembly.    |
|                                                 |                                                                                           | Users who need to create a   |
|                                                 |                                                                                           | stand-alone                  |
|                                                 |                                                                                           | [CoordSystemsMgr]{.selflink} |
|                                                 |                                                                                           | object should use the public |
|                                                 |                                                                                           | default constructor.         |
|                                                 |                                                                                           | :::                          |
+-------------------------------------------------+-------------------------------------------------------------------------------------------+------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID4RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

::: {#ID4RBSection .collapsibleSection}
+-------------------------------------------------------+------------------------------------------------------------------------------------------------+------------------------------+
|                                                       | Name                                                                                           | Description                  |
+=======================================================+================================================================================================+==============================+
| ![Public                                              | [InteropCoordSystemsMgr](P_Intergraph_CoordSystems_CoordSystemsMgr_InteropCoordSystemsMgr.htm) | ::: summary                  |
| property](../icons/pubproperty.gif "Public property") |                                                                                                | This property returns the    |
|                                                       |                                                                                                | internal interop             |
|                                                       |                                                                                                | CoordSystemsMgr used in this |
|                                                       |                                                                                                | implementation, in order for |
|                                                       |                                                                                                | Intergraph assemblies        |
|                                                       |                                                                                                | outside of the Coordinate    |
|                                                       |                                                                                                | Systems deliverable to be    |
|                                                       |                                                                                                | able to pass a reference to  |
|                                                       |                                                                                                | the interop CoordSystemsMgr  |
|                                                       |                                                                                                | object within their own API  |
|                                                       |                                                                                                | that may be built            |
|                                                       |                                                                                                | referencing the Coordinate   |
|                                                       |                                                                                                | Systems interop assembly.    |
|                                                       |                                                                                                | These users will need this   |
|                                                       |                                                                                                | property in the case where   |
|                                                       |                                                                                                | they are given a public      |
|                                                       |                                                                                                | [CoordSystemsMgr]{.selflink} |
|                                                       |                                                                                                | object and need to use it in |
|                                                       |                                                                                                | the context of API that      |
|                                                       |                                                                                                | requires the interop         |
|                                                       |                                                                                                | CoordSystemsMgr object.      |
|                                                       |                                                                                                | :::                          |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------+------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID5RBToggle
.collapseToggle}Explicit Interface Implementations]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID5RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID5RB', event)"
tabindex="0"}
:::

::: {#ID5RBSection .collapsibleSection}
+-----------------------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------+
|                                                                                         | Name                                                                                                                                           | Description                                                                            |
+=========================================================================================+================================================================================================================================================+========================================================================================+
| ![Explicit interface                                                                    | [ICoordSystemsMgr[]{#LSTD6B7AFF7_3}](P_Intergraph_CoordSystems_CoordSystemsMgr_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm) | ::: summary                                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                | Dictionary of named                                                                    |
| property](../icons/privproperty.gif "Private property")                                 | AltPathDictionary                                                                                                                              | [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm) interface     |
|                                                                                         |                                                                                                                                                | references.                                                                            |
|                                                                                         |                                                                                                                                                | :::                                                                                    |
+-----------------------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystemsMgr[]{#LSTD6B7AFF7_4}](P_Intergraph_CoordSystems_CoordSystemsMgr_Intergraph_CoordSystems_ICoordSystemsMgr_BaseCoordSystem.htm)   | ::: summary                                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                | Returns the [ICoordSystem](T_Intergraph_CoordSystems_ICoordSystem.htm) interface for   |
| property](../icons/privproperty.gif "Private property")                                 | BaseCoordSystem                                                                                                                                | the base coordinate system. The base coordinate system is the central coordinate       |
|                                                                                         |                                                                                                                                                | system to which all of the alternate coordinate system paths managed by this           |
|                                                                                         |                                                                                                                                                | [ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm) interface connect,  |
|                                                                                         |                                                                                                                                                | thus allowing point transformations from the base coordinate system's reference spaces |
|                                                                                         |                                                                                                                                                | to alternate reference spaces (and vice versa).                                        |
|                                                                                         |                                                                                                                                                | :::                                                                                    |
+-----------------------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [ICoordSystemsMgr[]{#LSTD6B7AFF7_5}](M_Intergraph_CoordSystems_CoordSystemsMgr_Intergraph_CoordSystems_ICoordSystemsMgr_CreateNamedPath.htm)   | ::: summary                                                                            |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                | Creates an alternate coordinate system transformation path, adds its                   |
| method](../icons/privmethod.gif "Private method")                                       | CreateNamedPath                                                                                                                                | [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm) interface to  |
|                                                                                         |                                                                                                                                                | the                                                                                    |
|                                                                                         |                                                                                                                                                | [AltPathDictionary](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm), |
|                                                                                         |                                                                                                                                                | and returns its                                                                        |
|                                                                                         |                                                                                                                                                | [IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm) interface to  |
|                                                                                         |                                                                                                                                                | the caller.                                                                            |
|                                                                                         |                                                                                                                                                | :::                                                                                    |
+-----------------------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID6RBToggle
.collapseToggle}Remarks]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID6RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID6RB', event)"
tabindex="0"}
:::

::: {#ID6RBSection .collapsibleSection}
The [ICoordSystemsMgr](T_Intergraph_CoordSystems_ICoordSystemsMgr.htm)
interface provides access to its base coordinate system through its
[BaseCoordSystem](P_Intergraph_CoordSystems_ICoordSystemsMgr_BaseCoordSystem.htm)
property. The paths to alternate systems are referenced as
[IAltCoordSystemPath](T_Intergraph_CoordSystems_IAltCoordSystemPath.htm)
interfaces found in the dictionary reached through its
[AltPathDictionary](P_Intergraph_CoordSystems_ICoordSystemsMgr_AltPathDictionary.htm)
property.
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID7RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID7RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID7RB', event)"
tabindex="0"}
:::

:::: {#ID7RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[Intergraph.CoordSystems Namespace](N_Intergraph_CoordSystems.htm)
:::
::::
::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
