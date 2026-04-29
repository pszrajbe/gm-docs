###### General Tab (Export To MicroStation 7 Parameters) {#t342915 .heading6}

This tab contains the seed, resource and output file names and its
paths. It also has an option to append to the existing file.

### Tab Options {#tab-options .heading3}

**Seed file**

Specify the name and complete path of the seed file to be used in the
creation of the output design file, which provides the coordinate system
for the output files. You must provide the complete path to the seed
file.  Type the name, or select one using the **Browse** button. This
option is used when a new output design file is generated to build the
required design file header elements.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The specified seed file must exist
at execution time or Schema Remodeler will report a successful
completion but no new design file will be created.

**Resource file**

Specify the name of the MicroStation font resource file to use in
generating symbol and text elements. Type the name, or select one using
the **Browse** button. A resource file must be specified when you export
point or text geometry.

**Output file**

The name of the file that contains the exported data. You can change the
filename and the folder in which it is located by using the **Browse**
button.

**Append to DGN file**

Check to append all the existing files.  If this check box is not
checked, the existing files are overwritten.
