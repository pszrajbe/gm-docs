#### Animating Styles {#t131005 .heading4}

Using the **Animate Style** icon on the **[Style
Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
.jumptemplate target="_self"}** dialog box, you can set animation for
legend entries.  The following workflow is an example operating
sequence.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You should only use animation to
provide emphasis for a small number of features within a map display; it
is not intended for application to a legend entry that displays a large
number of features.  Misuse may result in poor map-display performance.

To Set Animation

1.  Start GeoMedia and open the USSampleData workspace.

2.  Click the *StateNameLabels* entry in the legend to highlight it;
    then right click and select **Style Properties** from the
    right-click menu.

3.  In the **Style Properties** dialog box, click **Animate Style**,
    which is the right-most button on the toolbar above the treeview.

4.  In the **[Animate
    Style](animate_style_dialog_box.htm "Animate Style Dialog Box"){#h131002
    .jumptemplate target="_self"}** dialog box, check the **Animate**
    check box; then select **Upon display.**

5.  Click **OK**.

6.  Select the
    **[Advanced](advanced_tab_style_properties.htm "Advanced Tab (Style Properties)"){#h131006
    .jumptemplate target="_self"}** tab in the **Style Properties**
    dialog box.

7.  Click the light-bulb icon in the row of the FontSize property to
    open the
    **[Animation](animation_(advanced_tab)_dialog_box.htm "Animation (Advanced Tab) Dialog Box"){#h131031
    .jumptemplate target="_self"}** dialog box.

8.  In the **Animation** dialog box, click **New** to open the **[Frame
    Properties](frame_properties_dialog_box.htm "Frame Properties Dialog Box"){#h131033
    .jumptemplate target="_self"}** dialog box.

9.  In the **Frame Properties** dialog box, change **Value** to 400
    (himetrics); then click **OK**.

10. Repeat Steps 7-9 with the value 800 (himetrics).

11. Click **OK** to close the **Animation** dialog box.

12. Click **OK** to close the **Style Properties** dialog box.

    The animation appears in the map window.

###  {#section .heading3}

To Turn Off Animation

1.  Click the *StateNameLabels* entry in the legend to highlight it;
    then right click and select **Style Properties** from the
    right-click menu.
2.  Click **Animate Style** to open the **Animate Style** dialog box.
3.  Uncheck the **Animate** check box.
4.  Click **OK** to close the **Animate Style** dialog box.
5.  Click **OK** to close the **Style Properties** dialog box.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}All animated content is drawn on
top of all other map content. An animated item\'s order on the legend
will not influence how it is displayed with other non-animated legend
items; however, it will influence how it is ordered between other
animated legend items.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Using Styles](131800.htm){target="_self"}                            |
|                                                                       |
| [Creating, Editing, and Managing                                      |
| Styles](creating_editing_and_managing_styles.htm){target="_self"}     |
|                                                                       |
| [Exporting and Importing Named                                        |
| Styles](exporting_importing_named_styless.htm){target="_self"}        |
+-----------------------------------------------------------------------+
