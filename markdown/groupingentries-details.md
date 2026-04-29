###### Grouping Legend Entries {#t367150 .heading6}

### Overview {#overview .heading3}

Grouping allows the selection of a range of legend entries to collapse
them into a group. This can simplify a long and complex Legend, or keep
like attributes together.

Grouping\'s result can be envisioned as a stack of Legend entries
represented by a single entry. All the entries in a group are designated
by a new Legend entry created to represent the group. The group is
initially assigned the color of the first Legend entry in the group. The
group value is displayed as a range of values from the first group value
to the last, with the first and last values separated by a dash. The new
group area (cell count) is the sum of the individual area entries; the
new group percent is the sum of the individual percent entries. Group
text is initially a blank text field that is filled in to describe the
group. All grouped Legend elements are lost when the group is ungrouped.

Once a range of entries has been grouped, they behave as a single entry.

There is no loss of information when entries are grouped: the original
color, value and text of each entry is stored separately from the
grouped information. The [Legend
window](legendwindow-details.htm "Legend Window"){#h367602 .jumptemplate
target="_self"} and grid layer in the [Edit
window](editwindow-details.htm "Edit"){#h367599 .jumptemplate
target="_self"} change their appearance when entries are grouped, but
return to their original appearance as soon as entries are ungrouped.

### Grouping Options {#grouping-options .heading3}

- [Arbitrary
  grouping](arbitrarygrouping-details.htm "Grouping an Arbitrary Number of Legend Entries"){#h367668
  .jumptemplate target="_self"}
- [Criteria-based
  grouping](criteriagrouping-details.htm "Grouping Legend Entries by Criteria"){#h367669
  .jumptemplate target="_self"}
- [Ungrouping](ungroupingentries-details.htm "Ungrouping Legend Entries"){#h367670
  .jumptemplate target="_self"}
