#### Executing Schema Remodeler from the Command Line {#t342887 .heading4}

You can execute Schema Remodeler transformations from the command
prompt. To run Schema Remodeler from the command prompt, the syntax is:
`Start SchemaRemodeler.exe <parameter file>`{.monospace}.  The parameter
file is a text file that contains the necessary settings.  The only
required parameter is `TransFile `{.monospace}(Transformation Warehouse
File).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If the command line fails, an
error log is created. For instance, if the parameter file does not exist
or is corrupt, or if the .dwt file specified in the parameter file is
not valid, a `SRBatchError.log`{.monospace} file is created with the
appropriate error message. This file is created in the user preference
path for log files. The user preference is saved from the last log file
path selected in interactive Schema Remodeler on the **Log** tab.

1.  To display the syntax of the parameter file, type
    `Start SchemaRemodeler.exe /?`{.monospace} at the command prompt.
    The dialog that describes the command line syntax opens.

    ![](o343086.png){#f343086 .hgdalloutputslinkedgeomediatemplate
    height="323" width="673" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} When running Schema
    Remodeler from the command line and the *ActiveFeatureSets* option
    in the parameter file is set, these feature sets only are considered
    active and are used as input to the utility. When running Schema
    Remodeler from the command line and the *ActiveFeatureSets* option
    in the parameter file is not set, the feature sets that were checked
    (specified as active) in the **Feature Sets** tab of Schema
    Remodeler are used as input to the utility.

2.  Click the **Example** tab to see the following example of a
    parameter file:

    ![](o343087.png){#f343087 .hgdalloutputslinkedgeomediatemplate
    height="323" width="673" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  See the [Minimum Requirements for Executing Schema
    Remodeler](minimum_requirements_for_running_schema_remodeler.htm "Minimum Requirements for Executing Schema Remodeler"){#h342961
    .jumptemplate target="_self"} to see the *minimum* files and options
    you need to have defined before you can execute this utility.
