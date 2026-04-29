## Insert Interactive Image Dialog Box {#t131517 .heading2}

This dialog box, which is accessed from **Raster \> Insert Images \>
Interactive** (GeoMedia Professional), allows you to manually place an
image geographically using two points.

### Dialog Box Options {#dialog-box-options .heading3}

**Image name**

Specifies the name of the image you want to insert into the specified
warehouse at the geographic location you specify by manually selecting
two points in the map window.

**Browse**

Accesses the **Browse for Image File** dialog box, from which you can
select an existing image.

**Insert image into**

**Warehouse**

Specifies the warehouse where you want to store the image. Only
[read-write](javascript:toggleInline('130932') "read-write"){#h130932
.expandinginlinetemplate target="_self"}[ A warehouse connection that
allows you to view, analyze, and change the data.]{#d130932
.expandinginline style="display:none"}
[connections](javascript:toggleInline('130801') "connection"){#h130801
.expandinginlinetemplate target="_self"}[ The link between a
GeoWorkspace and a warehouse.]{#d130801 .expandinginline
style="display:none"} are shown. Select a warehouse connection from the
list.

**Feature class**

Specifies the feature class to which the image will be added. Select an
existing feature class or type a new feature class name.

**Style**

Click on the **Style** button to display the **[Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}** [dialog
box](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
.jumptemplate target="_self"}. This allows you to specify the image
style to be applied to the new legend entry.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} A valid image feature class must
have a primary key of type *autonumber*.  The **Insert Interactive
Image** and **Insert Georeferenced Image** commands will automatically
insert this key into any new image feature classes they create.  Image
feature classes created with other tools will not be usable unless they
also have a primary key of type **autonumber**.
