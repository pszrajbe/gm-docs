##### Downhill Accumulation Troubleshooting {#t367276 .heading5}

Here are error messages that may be encountered while using this
command, and some suggested remedies:

### Error, the elevation map has no data units. {#error-the-elevation-map-has-no-data-units. .heading3}

Choose the **Information** command and specify the data units for the
**Surface grid layer**.

### Error, a flow direction code is not VOID, 1, 2, 4, 8, 16, 32, 64, 128. {#error-a-flow-direction-code-is-not-void-1-2-4-8-16-32-64-128. .heading3}

The command has encountered an unexpected cell value. Ensure that the
flow direction layer is encoded only with the [cardinal directional
values](downhillpath-details.htm "Downhill Path"){#h367583 .jumptemplate
target="_self"}.
