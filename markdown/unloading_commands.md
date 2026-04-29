### Unloading User Commands {#t132477 .heading3}

**Unload User Command** allows you to unload a custom command. The
command is still available, but **Unload User Command** unloads the DLL
from memory if no longer used. This command gives the custom command
writer the ability to edit, rebuild, and rerun the command without
exiting the software.

1.  Select ![Application button](o441029.png){#f441029
    .hgdalloutputslinkedgeomediatemplate height="24" width="45"
    vspace="0" hspace="0" align="bottom" border="0"} **\>** **Customize
    \> Unload User Command** .

2.  On the **[Unload
    Command](unload_command_dialog_box.htm "Unload Command Dialog Box"){#h132480
    .jumptemplate target="_self"}** dialog box, select the custom
    command(s) from the list that you want to unload.

3.  Click **OK**.

    The DLL(s) for the selected custom command(s) is unloaded from
    memory.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- **Unload User Command** does not stop a process; it only unloads the
  DLL from memory if it is no longer used. If the DLL is still in use,
  **Unload User Command** will not give any errors when trying to unload
  the custom command.
- While all product and custom commands are shown on the dialog box, you
  may only select custom commands to unload.
- Unloaded commands can be restarted by selecting the command from a
  tab.
