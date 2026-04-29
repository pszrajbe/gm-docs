#### Fix Connectivity Dialog Box {#t131684 .heading4}

Select **Toolbox \> Validate Connectivity \> Fix Connectivity** to open
the **Fix Connectivity** dialog box. Use this dialog box to remove fix
connectivity problems within and between feature classes.

![](o761932.png){#f761932 .hgdalloutputslinkedgeomediatemplate
height="230" width="243" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Box Options {#dialog-box-options .heading3}

**Fix connectivity errors in**

Specify the query from [Query
Connectivity](validating_connectivity.htm "Query Connectivity"){#h131682
.jumptemplate target="_self"} anomalies that needs to be fixed.

**Connectivity errors to fix**

Select one or all check boxes to specify the type of error to be fixed.

**Trim overshoots**

Select to automatically trim overshoots to the first intersection with
another feature geometry.

**Extend undershoots**

Select to automatically extend undershoots to the first intersection
with another feature geometry.

**Break crossing lines**

Select to automatically break features into two wherever there are
intersecting lines that are not already broken. The attributes of the
first feature are copied to the new feature.

**Insert vertex in crossing lines**

Select to automatically insert a vertex in crossing lines.
