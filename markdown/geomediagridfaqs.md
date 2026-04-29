### Grid Analysis Frequently Asked Questions {#t367050 .heading3}

## Study Area {#study-area .heading2}

**Q**: What is a Study Area?

**A**: A Study Area is a tool for organizing and managing the grid
layers used in Grid Analysis.

All grid layers belonging to a Study Area share certain characteristics:

- all grid layers belonging to a Study Area fall within the bounds of
  the Study Area. Study Areas are always rectangular in shape
- all grid layers belonging to a Study Area have the same geographic
  projection, coordinate system, and cell resolution
- all Study Areas begin numbering rows and columns at 0,0. Rows progress
  downward and columns progress left to right.

Study Area parameters can be viewed by choosing the **Study Area List**
command.

**Q**: Why do Study Areas exist?

**A**: The Study Area mechanism ensures that grid layers used together
in grid commands share a common projection and data resolution.

Study Areas are also used when a grid layer is created by rasterizing a
feature class. The Study Area defines the location and extent of the
vector data being rasterized, as well as the projection, coordinate
system, and cell resolution of the resulting grid layer.

**Q**: How many Study Areas can exist in a GeoWorkspace?

**A**: A GeoWorkspace can have multiple Study Areas. A Study Areas
belongs to a connection, and while a connection can have more than one
Study Area, only one Study Area can be active at a time. Only the grid
layers belonging to the active Study Area are available for grid
analysis.

The Study Area List Window shows in tree form the connections, Study
Areas, and grid layers associated with a GeoWorkspace, and how they
relate to each other.

To make a Study Area active, choose the **Study Area List** command, and
select the desired connection and Study Area.

**Q**: How are Study Areas created?

**A**: Study Areas can be created in three ways: manually, by importing
a grid layer, or by copying an existing Study Area.

To create a Study Area manually:

1.  Select the desired geographic projection and coordinate system for
    the Map View (using the **GeoWorkspace Coordinate System** command
    in GeoMedia Desktop).
2.  On the **Grid** tab, in the **Study Area** panel, click **Define
    New** and click and drag the pointer in the Map View Window to
    define a rectangle that sets the extent of the Study Area.
3.  Once the rectangle is drawn, the Set up Grid Study Area dialog box
    appears. Enter the Study Area name, the connection that will store
    the Study Area (and subsequent grid layer), and the cell resolution,
    and click Apply.

A Study Area can be created by importing a grid layer. When a grid layer
is imported into Grid Analysis, a new Study Area is automatically
created.

1.  On the **Grid** tab, in the **Study Area** panel, click **Import**.
2.  When importing grid-based data the process automatically creates a
    Study Area that matches the extent, geographic projection,
    coordinate system, and cell resolution of the data.

A Study Area can be created by copying an existing Study Area:

1.  On the **Grid** tab, in the **Study Area** panel, click
    **Duplicate**.
2.  In the Duplicate dialog box, specify the source connection and Study
    Area, and the destination connection and new Study Area name, and
    whether desktop files (grid layer files) are to be duplicated. A
    Study Area may be duplicated to a new warehouse. This may be done to
    facilitate the use of shared grid data (see the section on sharing)

**Q**: Can the extents of a Study Area be expanded?

**A:** When a grid layer is copied/reprojected into a Study Area, the
destination Study Area expands as necessary to contain the layer.

**Q**: How can Study Areas be shared among users?

**A**: The recommended method is to duplicate the Study Area to a local
warehouse. When duplicating the warehouse, deselect the Duplicate
Desktop Files option. This will leave the grid layer files on the shared
data area, and only reference that data in the Study Areas. Any new
layers created will be stored locally. The local (duplicated) Study Area
can be deleted without affecting the original Study Area. Any local
files can be copied back to the shared data area for others to access.

**Q:** How do I migrate my Study Area information from a Microsoft
Access warehouse to an SQL warehouse?

**A:** Use the following workflow:

1.  Open the workspace that is connected to the source warehouse that
    contains the Study Areas to be copied.
2.  Create a read-write connection to the destination warehouse.
3.  If there are map features other than Study Areas that need to be
    copied, use the **Output to Feature Classes** command to copy these
    features to the destination warehouse. However, do not select any of
    the Study Area features (names starting with MFCom\*) to be copied
    by the **Output to Feature Classes** command.
4.  Use the **Duplicate Study Area** command to recreate the study areas
    from the source warehouse as new Study Areas in the destination
    warehouse. When prompted, enter the directory path where the Study
    Area data should be stored on the local system.
5.  Close or delete the source warehouse connection from the workspace.
6.  Save the workspace.

## Grid Layers {#grid-layers .heading2}

**Q:** How are grid layers created in Grid Analysis?

**A**: There are five ways to create new grid layer in Grid Analysis:

1.  Grid layers can be imported using the **Import** command.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Non-square cells
    are not supported by Grid Analysis.

2.  A vector feature class can be rasterized to create a grid layer
    using the **Rasterize Features** command.

3.  A new, blank (univalued) grid layer can be created using the **New**
    command.

4.  A grid layer can be duplicated in the same Study Area, using the
    **Duplicate** command, or copied (and reprojected, if necessary) to
    a different Study Area, using the **Reproject** command.
    Alternately, a Study Area and all the grid layers belonging to it
    can be duplicated using the **Duplicate** command.

5.  A grid layer is created every time an analysis command is executed.
    This is probably the most common means of adding grid layers to a
    Study Area.

6.  Grid layers at the top lefthand corner of the Study Area will have
    an origin of 0,0. Other positions will have row/column origins
    relative to this. Rows progress downward and columns progress left
    to right.

**Q**: What happens when a grid layer is copied from one Study Area to
another?

**A**: If the Study Areas in question have the same coordinate system
and cell resolution, the copying of the grid layer is relatively easy,
as no reprojection takes place. The data file associated with the layer
is copied and referenced in a new grid layer entry in the layer table
for the receiving Study Area.

If the Study Areas in question have different coordinate systems or cell
resolutions, then the layer is reprojected when it is copied into the
new Study Area. The reprojection will alter the geometry of the layer
using an image warping technique; there is the possibility of data loss
in the warping process.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The use of data warping (movement
to other coordinate systems) should be kept to a minimum.

## Connections and Warehouses {#connections-and-warehouses .heading2}

**Q**: How are Study Areas and grid layers organized in the warehouse?

**A**: Study Area information is stored in a Study Area table within the
connected GeoMedia warehouse. This means that Study Areas are \"owned\"
by warehouses and accessed through warehouse connections.\
\
The grid layers that belong to a Study Area are stored in another table.
There is a layer table created for every unique coordinate system used
by a Study Area. Layers belonging to Study Areas with the same
coordinate system coexist in the same table. This is transparent from
the user\'s point of view and is done to avoid creating new tables in
GeoMedia Desktop (a somewhat time-consuming process).\
\
Each grid layer record in a layer table describes a grid layer. This
includes the source of the data, type of data, any connected attribute
databases, a GeoMedia RasterGeometry that represents that object when
placed in a MapView, and a reference to the map file (.mfm) that
contains the data.\
\
The actual grid layer files (.mfm files) are external files that are
stored in a folder prefixed with the warehouse name followed by the word
\"Grids\".\
\
**Q**: What needs to be considered when moving warehouses that contain
grid data?

**A**: Because the grid layers are not stored in the warehouse, these
files must be moved as well as the warehouse. References to the grid
files are relative to the warehouse, except for shared files stored
outside of the warehouse grids folder. The warehouse file and the
warehouse folder can be moved anywhere as long as they are moved
together.

**Q**: Can a warehouse containing grid data be renamed?

**A**: References to the grid files are relative to the warehouse,
except for shared files stored outside of the warehouse grids folder.
The warehouse file can be renamed, provided the warehouse folder is also
renamed with the warehouse name prefix followed by the word \"Grids\".
