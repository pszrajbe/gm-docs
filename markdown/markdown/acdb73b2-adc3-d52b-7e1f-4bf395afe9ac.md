![Collapse
image](../icons/collapse_all.gif "Collapse image"){#collapseImage
style="display:none; height:0; width:0;"}![Expand
Image](../icons/expand_all.gif "Expand Image"){#expandImage
style="display:none; height:0; width:0;"}![](../icons/collapse_all.gif){#collapseAllImage
style="display:none; height:0; width:0;"}![](../icons/expand_all.gif){#expandAllImage
style="display:none; height:0; width:0;"}![](../icons/dropdown.gif){#dropDownImage
style="display:none; height:0; width:0;"}![](../icons/dropdownHover.gif){#dropDownHoverImage
style="display:none; height:0; width:0;"}![Copy
image](../icons/copycode.gif "Copy image"){#copyImage
style="display:none; height:0; width:0;"}![CopyHover
image](../icons/copycodeHighlight.gif "CopyHover image"){#copyHoverImage
style="display:none; height:0; width:0;"}

:::: {#header}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  [![](../icons/collapse_all.gif){#toggleAllImage .toggleAll} Collapse AllExpand All ]{onclick="ExpandCollapseAll(toggleAllImage)" style="cursor:default;" onkeypress="ExpandCollapseAll_CheckKey(toggleAllImage, event)" tabindex="0"}    [![](../icons/dropdown.gif){#devlangsDropdownImage} Code: All Code: Multiple Code: C# Code: Visual Basic Code: Visual C++ ]{#devlangsDropdown .filter tabindex="0"}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {#devlangsMenu}
C#\

Visual Basic\

Visual C++\
:::

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  [Intergraph Grid Analysis Platform]{#runningHeaderText}
  [InsolationRasterAdaptor[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}ReadTile Method ]{#nsrTitle}
  [InsolationRasterAdaptor Class](d1be6392-5f6f-0c21-8a82-c1cb4a0e8e2b.htm) [Example](#exampleToggle){onclick="OpenSection(exampleToggle)"} [See Also](#seeAlsoToggle){onclick="OpenSection(seeAlsoToggle)"} [[Send Feedback](javascript:SubmitFeedback('','Intergraph%20Grid%20Analysis%20Platform','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback');)]{#headfeedbackarea .feedbackhead}
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  --
  --
::::

:::::::::::::::::: {#mainSection}
::::::::::::::: {#mainBody}
::: {#allHistory .saveHistory onsave="saveAll()" onload="loadAll()"}
:::

[]{style="color: DarkGray"}

::: summary
Allows the user to request a tile of data from the RasterAdaptor
:::

**Namespace:** [Intergraph.GridAnalysis.RasterAdaptors.Operations](7f03c8a4-d93e-4fb8-4dcf-08fad70d6d40.htm)\
**Assembly:** [GridAnalysis]{sdata="assembly"} (in GridAnalysis.dll)
Version: 1.0.0.0 (1.0.0.5)

# [![](../icons/collapse_all.gif){#syntaxToggle .toggle}Syntax]{onclick="ExpandCollapse(syntaxToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(syntaxToggle, event)" tabindex="0"} {#syntax .heading}

::::: {#syntaxSection .section style=""}
::: {#syntaxCodeBlocks .code}
[]{codelanguage="CSharp"}

+-----------------------------------------------------------------------+
| C#                                                                    |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| public override RasterTileStream ReadTile(                            |
|     int tileId,                                                       |
|     ref int xOriginBuffer,                                            |
|     ref int yOriginBuffer,                                            |
|     ref int xBuffer,                                                  |
|     ref int yBuffer,                                                  |
|     int streamId                                                      |
| )                                                                     |
| ```                                                                   |
+-----------------------------------------------------------------------+

[]{codelanguage="VisualBasicDeclaration"}

+-----------------------------------------------------------------------+
| Visual Basic                                                          |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| Public Overrides Function ReadTile ( _                                |
|     tileId As Integer, _                                              |
|     ByRef xOriginBuffer As Integer, _                                 |
|     ByRef yOriginBuffer As Integer, _                                 |
|     ByRef xBuffer As Integer, _                                       |
|     ByRef yBuffer As Integer, _                                       |
|     streamId As Integer _                                             |
| ) As RasterTileStream                                                 |
| ```                                                                   |
+-----------------------------------------------------------------------+

[]{codelanguage="ManagedCPlusPlus"}

+-----------------------------------------------------------------------+
| Visual C++                                                            |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| public:                                                               |
| virtual RasterTileStream^ ReadTile(                                   |
|     int tileId,                                                       |
|     int% xOriginBuffer,                                               |
|     int% yOriginBuffer,                                               |
|     int% xBuffer,                                                     |
|     int% yBuffer,                                                     |
|     int streamId                                                      |
| ) override                                                            |
| ```                                                                   |
+-----------------------------------------------------------------------+
:::

::: {#parameters}
#### Parameters {.subHeading}

[tileId]{.parameter}
:   Type:
    [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Int32](http://msdn2.microsoft.com/en-us/library/td2s409d){target="_blank"}\
    Tile Id value

<!-- -->

[xOriginBuffer]{.parameter}
:   Type:
    [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Int32](http://msdn2.microsoft.com/en-us/library/td2s409d){target="_blank"}[%]{.cpp}\
    X origin of a buffer around the tile

<!-- -->

[yOriginBuffer]{.parameter}
:   Type:
    [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Int32](http://msdn2.microsoft.com/en-us/library/td2s409d){target="_blank"}[%]{.cpp}\
    Y origin of a buffer around the tile

<!-- -->

[xBuffer]{.parameter}
:   Type:
    [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Int32](http://msdn2.microsoft.com/en-us/library/td2s409d){target="_blank"}[%]{.cpp}\
    X buffer value

<!-- -->

[yBuffer]{.parameter}
:   Type:
    [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Int32](http://msdn2.microsoft.com/en-us/library/td2s409d){target="_blank"}[%]{.cpp}\
    Y buffer value

<!-- -->

[streamId]{.parameter}
:   Type:
    [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Int32](http://msdn2.microsoft.com/en-us/library/td2s409d){target="_blank"}\
    Stream Id value
:::

#### Return Value {#return-value .subHeading}

RasterTileStream stream object
:::::

# [![](../icons/collapse_all.gif){#remarksToggle .toggle}Remarks]{onclick="ExpandCollapse(remarksToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(remarksToggle, event)" tabindex="0"} {#remarks .heading}

::: {#remarksSection .section style=""}
Allows the user to request a buffer around a tile. In addition to
requesting a 1024 tile, the user might need 3 row/column buffer around
the edge of the tile for their algorithms for function (i.e., scanning
window/kernel algorithms). If the requested buffer is not available, the
buffer values returned will reflect that. For example, if the user
passes in 3 as a value for the xOriginBuffer, but the tile hugs the left
edge of the source raster, the value will come out of the function as a
0, indicating no buffer is available on that edge.
:::

# [![](../icons/collapse_all.gif){#exampleToggle .toggle}Examples]{onclick="ExpandCollapse(exampleToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(exampleToggle, event)" tabindex="0"} {#examples .heading}

::::: {#exampleSection .section style=""}
Using ReadTile within a ReadTile operation []{#cbc_1 x-lang="CSharp"
codelanguage="CSharp"}

::: highlight-title
[![](../icons/CopyCode.gif){style="margin-right: 5px;"}Copy]{.highlight-copycode
onkeypress="javascript:CopyColorizedCodeCheckKey(this.parentNode, event);"
tabindex="0" onmouseover="CopyCodeChangeIcon(this)"
onmouseout="CopyCodeChangeIcon(this)"
onclick="javascript:CopyColorizedCode(this.parentNode);"}C#
:::

::: code
``` {xml:space="preserve"}
public override RasterTileStream ReadTile(int tileId, ref int xOriginBuffer, ref int yOriginBuffer, ref int xBuffer, ref int yBuffer, int streamId)
{
  try
  {
    ...

    DataExtents clrRect = GetRasterBufferExtents(tileId, ref xOriginBuffer, ref yOriginBuffer, ref xBuffer, ref yBuffer); 

    RasterTileStream data = SourceRaster.ReadTile(tileId, ref xOriginBuffer, ref yOriginBuffer, ref xBuffer, ref yBuffer, streamId);        

    ...
  }
  ...
}
```
:::
:::::

# [![](../icons/collapse_all.gif){#seeAlsoToggle .toggle}See Also]{onclick="ExpandCollapse(seeAlsoToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(seeAlsoToggle, event)" tabindex="0"} {#see-also .heading}

::::: {#seeAlsoSection .section style=""}
::: seeAlsoStyle
[InsolationRasterAdaptor
Class](d1be6392-5f6f-0c21-8a82-c1cb4a0e8e2b.htm)
:::

::: seeAlsoStyle
[Intergraph.GridAnalysis.RasterAdaptors.Operations
Namespace](7f03c8a4-d93e-4fb8-4dcf-08fad70d6d40.htm)
:::
:::::
:::::::::::::::

:::: {#footer}
::: footerLine
![Footer image](../icons/footer.gif "Footer image"){width="100%"
height="3px"}
:::

[]{#feedback}[]{#fb .feedbackcss}
::::
::::::::::::::::::
