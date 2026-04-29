::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems Active X Controls API Reference
:::

::::::::::::::::::::::::::::::: pageBody
:::::::::::::::::::::::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # AxCCSDefCoordSystem Class                                           |
+-----------------------------------------------------------------------+

[]{.introStyle}

::: summary
The [AxCCSDefCoordSystem]{.selflink} object implements a .NET API for
the Define Coordinate System Dialog ActiveX control. The
[AxCCSDefCoordSystem]{.selflink} class derives from the system\'s
abstract
[AxHost](https://docs.microsoft.com/dotnet/api/system.windows.forms.axhost){target="_blank"}
class and adds functionality specific to the control by implementing the
[IDefineCoordSystem](T_Intergraph_CoordSystems_AxControls_IDefineCoordSystem.htm)
interface.
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Inheritance Hierarchy]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
[System[]{#LST24787B20_0}](https://docs.microsoft.com/dotnet/api/system.object){target="_blank"}

Object\
  [System[]{#LST24787B20_1}](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject){target="_blank"}

MarshalByRefObject\
    [System.ComponentModel[]{#LST24787B20_2}](https://docs.microsoft.com/dotnet/api/system.componentmodel.component){target="_blank"}

Component\
      [System.Windows.Forms[]{#LST24787B20_3}](https://docs.microsoft.com/dotnet/api/system.windows.forms.control){target="_blank"}

Control\
        [System.Windows.Forms[]{#LST24787B20_4}](https://docs.microsoft.com/dotnet/api/system.windows.forms.axhost){target="_blank"}

AxHost\
          [CCSCtlAxHost]{.nolink}\
            [Intergraph.CoordSystems.AxControls[]{#LST24787B20_5}]{.selflink}

AxCCSDefCoordSystem\
:::

**Namespace:**
 [Intergraph.CoordSystems.AxControls](N_Intergraph_CoordSystems_AxControls.htm)\
**Assembly:**  Intergraph.CoordSystems.AxControls (in
Intergraph.CoordSystems.AxControls.dll) Version: 16.8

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
public class AxCCSDefCoordSystem : CCSCtlAxHost, 
    IDefineCoordSystem
```
:::

::: {#ID1EDCA_code_Div2 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
Public Class AxCCSDefCoordSystem
    Inherits CCSCtlAxHost
    Implements IDefineCoordSystem
```
:::

::: {#ID1EDCA_code_Div3 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
public ref class AxCCSDefCoordSystem : public CCSCtlAxHost, 
    IDefineCoordSystem
```
:::

::: {#ID1EDCA_code_Div4 .codeSnippetContainerCode style="display: none"}
``` {xml:space="preserve"}
type AxCCSDefCoordSystem =  
    class
        inherit CCSCtlAxHost
        interface IDefineCoordSystem
    end
```
:::
:::::::::
:::::::::::::::
::::::::::::::::

The [AxCCSDefCoordSystem]{.selflink} type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID3RBToggle
.collapseToggle}Constructors]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID3RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID3RB', event)"
tabindex="0"}
:::

::: {#ID3RBSection .collapsibleSection}
+-------------------------------------------------+-------------------------------------------------------------------------------------------+-----------------------+
|                                                 | Name                                                                                      | Description           |
+=================================================+===========================================================================================+=======================+
| ![Public                                        | [AxCCSDefCoordSystem](M_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem__ctor.htm) | ::: summary           |
| method](../icons/pubmethod.gif "Public method") |                                                                                           | Creates a new Windows |
|                                                 |                                                                                           | Forms wrapper over an |
|                                                 |                                                                                           | instance of the       |
|                                                 |                                                                                           | Define Coordinate     |
|                                                 |                                                                                           | System Dialog         |
|                                                 |                                                                                           | control.              |
|                                                 |                                                                                           | :::                   |
+-------------------------------------------------+-------------------------------------------------------------------------------------------+-----------------------+

[Top](#PageHeader)
:::

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID4RBToggle
.collapseToggle}Explicit Interface Implementations]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID4RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID4RB', event)"
tabindex="0"}
:::

::: {#ID4RBSection .collapsibleSection}
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
|                                                                                         | Name                                                                                                                                                                             | Description                                                                                                       |
+=========================================================================================+==================================================================================================================================================================================+===================================================================================================================+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_6}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_Caption.htm)               | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns the name displayed on the window title bar.                                                       |
| property](../icons/privproperty.gif "Private property")                                 | Caption                                                                                                                                                                          | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_7}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_ContainerWindowHandle.htm) | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns the handle for the container window in which the dialog will be centered when the                 |
| property](../icons/privproperty.gif "Private property")                                 | ContainerWindowHandle                                                                                                                                                            | [DialogLeft](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogLeft.htm) and                          |
|                                                                                         |                                                                                                                                                                                  | [DialogTop](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogTop.htm) properties are not used.       |
|                                                                                         |                                                                                                                                                                                  | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_8}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_CoordSystem.htm)           | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns the coordinate system that the control defines or reviews, using an [ICoordSystem]{.nolink}       |
| property](../icons/privproperty.gif "Private property")                                 | CoordSystem                                                                                                                                                                      | interface.                                                                                                        |
|                                                                                         |                                                                                                                                                                                  | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_9}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogLeft.htm)            | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns the position of the left side of the dialog box in twips.                                         |
| property](../icons/privproperty.gif "Private property")                                 | DialogLeft                                                                                                                                                                       | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_10}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogTop.htm)            | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns the position of the top side of the dialog box in twips.                                          |
| property](../icons/privproperty.gif "Private property")                                 | DialogTop                                                                                                                                                                        | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_11}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_FilePath.htm)             | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns the folder path to be used by the OpenFileDialog and SaveAsFileDialog dialog boxes when they are  |
| property](../icons/privproperty.gif "Private property")                                 | FilePath                                                                                                                                                                         | invoked from the Load\... and Sasve As\... buttons.                                                               |
|                                                                                         |                                                                                                                                                                                  | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_12}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_PaperMeasurement.htm)     | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns whether the radio button option for \"Paper (scaled)\" should be displayed within the Measurement |
| property](../icons/privproperty.gif "Private property")                                 | PaperMeasurement                                                                                                                                                                 | interpretation group on the Units and Formats tab.                                                                |
|                                                                                         |                                                                                                                                                                                  | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_13}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_ReadOnly.htm)             | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns whether the control should be invoked in a read-only mode. When invoked as read-only, the Load    |
| property](../icons/privproperty.gif "Private property")                                 | ReadOnly                                                                                                                                                                         | and OK buttons are disabled and no editing of values is allowed. The user may only review the settings of the     |
|                                                                                         |                                                                                                                                                                                  | coordinate system described by the given [ICoordSystem]{.nolink} interface and optionally save them to a file.    |
|                                                                                         |                                                                                                                                                                                  | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_14}](M_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_Show.htm)                 | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Invokes the Define Coordinate System Dialog Control for use.                                                      |
| method](../icons/privmethod.gif "Private method")                                       | Show                                                                                                                                                                             | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_15}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_TabsEnabled.htm)          | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns the set of tabs displayed on the control in the form of a bitmask. Individual tabs may be enabled |
| property](../icons/privproperty.gif "Private property")                                 | TabsEnabled                                                                                                                                                                      | or disabled by using values from the                                                                              |
|                                                                                         |                                                                                                                                                                                  | [CCSDefCoordSystemTabUsageConstants](T_Intergraph_CoordSystems_AxControls_CCSDefCoordSystemTabUsageConstants.htm) |
|                                                                                         |                                                                                                                                                                                  | enumeration to set or clear the appropriate bit in the                                                            |
|                                                                                         |                                                                                                                                                                                  | [TabsEnabled](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_TabsEnabled.htm) property.                  |
|                                                                                         |                                                                                                                                                                                  | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_16}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_TwoD.htm)                 | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns whether the control should display any graphical user interface that relates to height values or  |
| property](../icons/privproperty.gif "Private property")                                 | TwoD                                                                                                                                                                             | that requires a three-dimensional coordinate system.                                                              |
|                                                                                         |                                                                                                                                                                                  | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Explicit interface                                                                    | [IDefineCoordSystem[]{#LST24787B20_17}](P_Intergraph_CoordSystems_AxControls_AxCCSDefCoordSystem_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_UnitsOfMeasure.htm)       | ::: summary                                                                                                       |
| implementation](../icons/pubinterface.gif "Explicit interface implementation")![Private |                                                                                                                                                                                  | Sets or returns the [IUnitsOfMeasure]{.nolink} interface that the control uses to display lists of available      |
| property](../icons/privproperty.gif "Private property")                                 | UnitsOfMeasure                                                                                                                                                                   | units.                                                                                                            |
|                                                                                         |                                                                                                                                                                                  | :::                                                                                                               |
+-----------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+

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
The typical sequence of usage for this class is as follows:

- Construct an [AxCCSDefCoordSystem]{.selflink} object.
- Call the
  [CreateControl[]{#LST24787B20_18}](https://docs.microsoft.com/dotnet/api/system.windows.forms.control.createcontrol#system-windows-forms-control-createcontrol){target="_blank"}
  method on the object. This creates the underlying ActiveX control.
- Use the control\'s explicit implementation of the
  [IDefineCoordSystem](T_Intergraph_CoordSystems_AxControls_IDefineCoordSystem.htm)
  interface to set the control\'s properties.
- Use the control\'s explicit implementation of the
  [IDefineCoordSystem](T_Intergraph_CoordSystems_AxControls_IDefineCoordSystem.htm)
  interface to display the control, using its
  [Show[]{#LST24787B20_19}](M_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_Show.htm)
  method.
- When finished with the control, call the
  [Dispose[]{#LST24787B20_20}](https://docs.microsoft.com/dotnet/api/system.componentmodel.component.dispose#system-componentmodel-component-dispose){target="_blank"}
  method on the object. This releases resources, including references on
  underlying interop objects.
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
[Intergraph.CoordSystems.AxControls
Namespace](N_Intergraph_CoordSystems_AxControls.htm)
:::
::::
::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
