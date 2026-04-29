#### Recode {#t367084 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Classification
\> Recode**.

The **Recode** command generates a **Result layer** in which each cell
is assigned a user-specified value, based on the value of the
corresponding cell in the **Source layer**.

A small spreadsheet-like table is used to specify what value is to be
assigned to what value, value list, or value range of the input map
layer. For example below, the value "0" in the new map layer will be
assigned to the\
value "18" in the input map layer; the value "1" will be assigned to the
values "19 through 31 inclusive"; the value "2" will be assigned to all
numbers \"32 and greater\"; and the value \"3\" will be assigned to the
values \"8\", \"9\", and \"12\". In the second and third cases, the
ellipsis (**\...**) is used to indicate a range. It can be used to
indicate greater or equal, less than or equal, or an inclusive range.
Any values in the Source layer not explicitly reassigned result in
\"VOID\" in the Result layer.

![](o367501.png){#f367501 .hgdalloutputslinkedgeomediatemplate
height="156" width="456" vspace="0" hspace="0" align="bottom"
border="0"}

### Inputs {#inputs .heading3}

Any grid layer can be used as input to the **Recode** command.

### Results {#results .heading3}

The Result layer will be of the same type (fixed-point or
floating-point) as the Source layer. When the **Carry over unaffected
zones** options has been checked, any Source layer values not explicited
assigned to new values will be carried over to the Result layer;
otherwise, unassigned values result in \"VOID.\"

When the **Build text strings for legend** option is chosen, the Result
layer legend contains text specifying the Source layer values that
produced each Result layer map zone.

### Details {#details .heading3}

The **Recode** command is typically used for data preparation, data
extraction, and layer editing.

[Recode Example](recode-example.htm "Recode Example"){#h367502
.jumptemplate target="_self"}
