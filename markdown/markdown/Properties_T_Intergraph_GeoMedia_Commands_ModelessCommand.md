::: {#PageHeader .pageHeader}
Intergraph GeoMedia Command Base Classes
:::

:::::::::: pageBody
::::::::: {#TopicContent .topicContent}
+-----------------------------------------------------------------------+
| # ModelessCommand Properties                                          |
+-----------------------------------------------------------------------+

[]{.introStyle}

The
[ModelessCommand](T_Intergraph_GeoMedia_Commands_ModelessCommand.htm)
type exposes the following members.

::: collapsibleAreaRegion
[![](../icons/SectionExpanded.png){#ID0RBToggle
.collapseToggle}Properties]{.collapsibleRegionTitle
onclick="SectionExpandCollapse('ID0RB')"
onkeypress="SectionExpandCollapse_CheckKey('ID0RB', event)"
tabindex="0"}
:::

::: {#ID0RBSection .collapsibleSection}
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
|                                                           | Name                                                                                                          | Description                                                       |
+===========================================================+===============================================================================================================+===================================================================+
| ![Public                                                  | [AllowAutoPan](P_Intergraph_GeoMedia_Commands_ModelessCommand_AllowAutoPan.htm)                               | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Indicates whether the Modeless command should allow the GeoMedia  |
|                                                           |                                                                                                               | automatic panning function to operate.                            |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [CursorType](P_Intergraph_GeoMedia_Commands_ModelessCommand_CursorType.htm)                                   | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Sets the cursor type that should be displayed in the GeoMedia map |
|                                                           |                                                                                                               | windows.                                                          |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [DeactivateOnEscape](P_Intergraph_GeoMedia_Commands_ModelessCommand_DeactivateOnEscape.htm)                   | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Indicates whether the Modeless command should deactivate on       |
|                                                           |                                                                                                               | pressing the Escape key.                                          |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [DeactivateOnRightClick](P_Intergraph_GeoMedia_Commands_ModelessCommand_DeactivateOnRightClick.htm)           | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Indicates whether the Modeless command should deactivate on       |
|                                                           |                                                                                                               | clicking the right mouse button.                                  |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [DynamicsInActiveMapviewOnly](P_Intergraph_GeoMedia_Commands_ModelessCommand_DynamicsInActiveMapviewOnly.htm) | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Indicates whether the Modeless command should allow the GeoMedia  |
|                                                           |                                                                                                               | dynamics function to operate only in the active mapview.          |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [DynamicsServices](P_Intergraph_GeoMedia_Commands_ModelessCommand_DynamicsServices.htm)                       | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | The purpose of this list is to allow the Modeless base class to   |
|                                                           |                                                                                                               | manage the mapview related properties of the Digitize and Edit    |
|                                                           |                                                                                                               | Services for the user. This service will maintain when to add and |
|                                                           |                                                                                                               | remove mapview to service                                         |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [GeoMediaWindowHandle](P_Intergraph_GeoMedia_Commands_ModalCommand_GeoMediaWindowHandle.htm)                  | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Wrapper object for GeoMedia Application\'s main HWnd              |
|                                                           |                                                                                                               | :::                                                               |
|                                                           |                                                                                                               |                                                                   |
|                                                           |                                                                                                               | (Inherited from                                                   |
|                                                           |                                                                                                               | [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).) |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [GMApplication](P_Intergraph_GeoMedia_Commands_ModalCommand_GMApplication.htm)                                | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | GMApplication property represents the GeoMedia Application object |
|                                                           |                                                                                                               | :::                                                               |
|                                                           |                                                                                                               |                                                                   |
|                                                           |                                                                                                               | (Inherited from                                                   |
|                                                           |                                                                                                               | [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).) |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [GMApplicationEvents](P_Intergraph_GeoMedia_Commands_ModalCommand_GMApplicationEvents.htm)                    | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | GMAppliactionEventPackage that sources GeoMedia Application       |
|                                                           |                                                                                                               | events that can be subscribed.                                    |
|                                                           |                                                                                                               | :::                                                               |
|                                                           |                                                                                                               |                                                                   |
|                                                           |                                                                                                               | (Inherited from                                                   |
|                                                           |                                                                                                               | [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).) |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Public                                                  | [IsDone](P_Intergraph_GeoMedia_Commands_ModalCommand_IsDone.htm)                                              | ::: summary                                                       |
| property](../icons/pubproperty.gif "Public property")     |                                                                                                               | Indicates if the command has finished processing or has been      |
|                                                           |                                                                                                               | deactivated                                                       |
|                                                           |                                                                                                               | :::                                                               |
|                                                           |                                                                                                               |                                                                   |
|                                                           |                                                                                                               | (Inherited from                                                   |
|                                                           |                                                                                                               | [ModalCommand](T_Intergraph_GeoMedia_Commands_ModalCommand.htm).) |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+
| ![Protected                                               | [MapviewEvents](P_Intergraph_GeoMedia_Commands_ModelessCommand_MapviewEvents.htm)                             | ::: summary                                                       |
| property](../icons/protproperty.gif "Protected property") |                                                                                                               | Gets a reference to the [MapviewEvents]{.nolink} class for        |
|                                                           |                                                                                                               | listening to events occurring on the map view                     |
|                                                           |                                                                                                               | :::                                                               |
+-----------------------------------------------------------+---------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------+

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
[ModelessCommand
Class](T_Intergraph_GeoMedia_Commands_ModelessCommand.htm)
:::

::: seeAlsoStyle
[Intergraph.GeoMedia.Commands
Namespace](N_Intergraph_GeoMedia_Commands.htm)
:::
:::::
:::::::::
::::::::::

::: {#pageFooter .pageFooter}
Copyright (C) 2019 Intergraph Corporation. All Rights Reserved.
:::
