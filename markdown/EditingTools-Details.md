##### Edit Window - Editing Tools {#t371125 .heading5}

![](o367642.png){#f367642 .hgdalloutputslinkedgeomediatemplate
height="290" width="729" vspace="0" hspace="0" align="bottom"
border="0"}

+--------------------------------------+-----------------------+---------------------------------------------------------------+
| Tool Icon                            | Name                  | Description                                                   |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o367643.png){#f367643            | **Select**            | This tool is used to select a single cell or rectangular set  |
| .hgdalloutputslinkedgeomediatemplate |                       | of cells in the grid layer. To select a single cell, position |
| height="21" width="22" vspace="0"    |                       | the cursor and click. The data value and color of the cell    |
| hspace="0" align="bottom"            |                       | will be displayed in the Drawing Value and Drawing Color      |
| border="0"}                          |                       | fields.                                                       |
|                                      |                       |                                                               |
|                                      |                       | To select a rectangular area, position the cursor and click   |
|                                      |                       | and drag. Use shift-click to resize or reshape the selection  |
|                                      |                       | marquee. The redrawn rectangle is anchored to its insertion   |
|                                      |                       | point (the first point selected). When more than one cell is  |
|                                      |                       | selected, the drawing color and value fields remain           |
|                                      |                       | unchanged.                                                    |
|                                      |                       |                                                               |
|                                      |                       | When one or more cells have been selected and the viewing     |
|                                      |                       | magnification is changed, the new view is centered on the     |
|                                      |                       | selection.                                                    |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o367644.png){#f367644            | **Cut**               | Use the Selection tool to define a single cell or a           |
| .hgdalloutputslinkedgeomediatemplate |                       | rectangular area of cells, and click **Cut**. The selected    |
| height="21" width="22" vspace="0"    |                       | cell(s) will be placed in the clipboard, and the selected     |
| hspace="0" align="bottom"            |                       | area will be replaced with cell(s) with data value VOID. If   |
| border="0"}                          |                       | the value VOID does not already exist in the layer with       |
|                                      |                       | another assigned color, the cells will be colored white. The  |
|                                      |                       | contents of the clipboard can be pasted elsewhere in the grid |
|                                      |                       | layer, or into another grid layer.                            |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o367645.png){#f367645            | **Copy**              | Use the Selection tool to define a single cell or a           |
| .hgdalloutputslinkedgeomediatemplate |                       | rectangular area of cells, and click **Copy**. The selected   |
| height="21" width="22" vspace="0"    |                       | cell(s) will be copied to the clipboard and the selected      |
| hspace="0" align="bottom"            |                       | cells will be unchanged. The contents of the Clipboard can be |
| border="0"}                          |                       | pasted elsewhere in the grid layer, or into another grid      |
|                                      |                       | layer.                                                        |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o367646.png){#f367646            | **Paste**             | This command places the clipboard contents into the active    |
| .hgdalloutputslinkedgeomediatemplate |                       | grid layer at the position of a selected cell. If more than   |
| height="21" width="22" vspace="0"    |                       | one cell is selected, the paste begins at the top left corner |
| hspace="0" align="bottom"            |                       | of the marquee and continues until the full contents of the   |
| border="0"}                          |                       | clipboard are pasted. The area pasted into the receiving grid |
|                                      |                       | layer is not constrained by the selection area: whatever is   |
|                                      |                       | in the clipboard will be pasted. However, if the pasted area  |
|                                      |                       | is too big to fit onto the destination grid layer, the pasted |
|                                      |                       | area will be cropped to fit.                                  |
|                                      |                       |                                                               |
|                                      |                       | Pasted cells with data values not originally found in the     |
|                                      |                       | destination layer retain their original color. Pasted cells   |
|                                      |                       | with data values found in the destination layer take on the   |
|                                      |                       | color of that zone in the destination layer.                  |
|                                      |                       |                                                               |
|                                      |                       | There are some restrictions on what can be pasted into a grid |
|                                      |                       | layer window. If the clipboard contents were not cut or       |
|                                      |                       | copied from a grid layer, then the contents cannot be pasted  |
|                                      |                       | into a grid layer. This means that text and graphics cannot   |
|                                      |                       | be pasted from the clipboard into a grid layer window. Note   |
|                                      |                       | also that the source and receiving grid layers must be of the |
|                                      |                       | same data type ([fixed                                        |
|                                      |                       | point](glossary.htm#o368992 "Fixed-Point Number"){#h369053    |
|                                      |                       | .jumptemplate target="_self"} or [floating                    |
|                                      |                       | point](glossary.htm#o368993 "Floating-Point Number"){#h369054 |
|                                      |                       | .jumptemplate target="_self"}).                               |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o367647.png){#f367647            | **Clear**             | Use the **Selection** tool to define a single cell or a       |
| .hgdalloutputslinkedgeomediatemplate |                       | rectangular area of cells and click **Clear**. All cells      |
| height="21" width="22" vspace="0"    |                       | within the selected area will be assigned the data value      |
| hspace="0" align="bottom"            |                       | VOID. If the value VOID does not already exist in the layer   |
| border="0"}                          |                       | with another assigned color, the cells will be colored white. |
|                                      |                       | Nothing will be placed in the clipboard.                      |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
| ![](o367648.png){#f367648            | **Undo**              | Clicking this button once undoes the most recent change made  |
| .hgdalloutputslinkedgeomediatemplate |                       | to the grid layer. Successive clicks sequentially undo        |
| height="21" width="22" vspace="0"    |                       | preceding changes, beginning with the most recent change, up  |
| hspace="0" align="bottom"            |                       | to 50 changes, or until the last saved version of the grid    |
| border="0"}                          |                       | layer is reached. This function cannot undo changes made      |
|                                      |                       | prior to the last save.                                       |
+--------------------------------------+-----------------------+---------------------------------------------------------------+
