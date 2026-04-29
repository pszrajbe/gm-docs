::: {#PageHeader .pageHeader}
Intergraph Coordinate Systems Active X Controls API Reference
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # IDefineCoordSystem Properties                                       |
+-----------------------------------------------------------------------+

[]{.introStyle}

The
[IDefineCoordSystem](T_Intergraph_CoordSystems_AxControls_IDefineCoordSystem.htm)
type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
|                                                       | Name                                                                                                       | Description                                                                                                       |
+=======================================================+============================================================================================================+===================================================================================================================+
| ![Public                                              | [Caption](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_Caption.htm)                             | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns the name displayed on the window title bar.                                                       |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ContainerWindowHandle](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_ContainerWindowHandle.htm) | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns the handle for the container window in which the dialog will be centered when the                 |
|                                                       |                                                                                                            | [DialogLeft](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogLeft.htm) and                          |
|                                                       |                                                                                                            | [DialogTop](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogTop.htm) properties are not used.       |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [CoordSystem](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_CoordSystem.htm)                     | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns the coordinate system that the control defines or reviews, using an [ICoordSystem]{.nolink}       |
|                                                       |                                                                                                            | interface.                                                                                                        |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [DialogLeft](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogLeft.htm)                       | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns the position of the left side of the dialog box in twips.                                         |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [DialogTop](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_DialogTop.htm)                         | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns the position of the top side of the dialog box in twips.                                          |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [FilePath](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_FilePath.htm)                           | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns the folder path to be used by the OpenFileDialog and SaveAsFileDialog dialog boxes when they are  |
|                                                       |                                                                                                            | invoked from the Load\... and Sasve As\... buttons.                                                               |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [PaperMeasurement](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_PaperMeasurement.htm)           | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns whether the radio button option for \"Paper (scaled)\" should be displayed within the Measurement |
|                                                       |                                                                                                            | interpretation group on the Units and Formats tab.                                                                |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [ReadOnly](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_ReadOnly.htm)                           | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns whether the control should be invoked in a read-only mode. When invoked as read-only, the Load    |
|                                                       |                                                                                                            | and OK buttons are disabled and no editing of values is allowed. The user may only review the settings of the     |
|                                                       |                                                                                                            | coordinate system described by the given [ICoordSystem]{.nolink} interface and optionally save them to a file.    |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [TabsEnabled](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_TabsEnabled.htm)                     | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns the set of tabs displayed on the control in the form of a bitmask. Individual tabs may be enabled |
|                                                       |                                                                                                            | or disabled by using values from the                                                                              |
|                                                       |                                                                                                            | [CCSDefCoordSystemTabUsageConstants](T_Intergraph_CoordSystems_AxControls_CCSDefCoordSystemTabUsageConstants.htm) |
|                                                       |                                                                                                            | enumeration to set or clear the appropriate bit in the                                                            |
|                                                       |                                                                                                            | [TabsEnabled](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_TabsEnabled.htm) property.                  |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [TwoD](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_TwoD.htm)                                   | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns whether the control should display any graphical user interface that relates to height values or  |
|                                                       |                                                                                                            | that requires a three-dimensional coordinate system.                                                              |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ![Public                                              | [UnitsOfMeasure](P_Intergraph_CoordSystems_AxControls_IDefineCoordSystem_UnitsOfMeasure.htm)               | ::: summary                                                                                                       |
| property](../icons/pubproperty.gif "Public property") |                                                                                                            | Sets or returns the [IUnitsOfMeasure]{.nolink} interface that the control uses to display lists of available      |
|                                                       |                                                                                                            | units.                                                                                                            |
|                                                       |                                                                                                            | :::                                                                                                               |
+-------------------------------------------------------+------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------+

[Top](#PageHeader)
:::

::: {#seeAlsoSection .collapsibleAreaRegion}
[![](../icons/SectionExpanded.png){#ID1RBToggle .collapseToggle}See
Also]{.collapsibleRegionTitle onclick="SectionExpandCollapse('ID1RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID1RB', event)"
tabindex="0"}
:::

::::: {#ID1RBSection .collapsibleSection}
#### Reference {#reference .subHeading}

::: seeAlsoStyle
[IDefineCoordSystem
Interface](T_Intergraph_CoordSystems_AxControls_IDefineCoordSystem.htm)
:::

::: seeAlsoStyle
[Intergraph.CoordSystems.AxControls
Namespace](N_Intergraph_CoordSystems_AxControls.htm)
:::
:::::
:::::::::
::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2010-2023 Intergraph Corporation. All Rights Reserved.
:::
