![ADDC UI](https://i.imgur.com/f3gcUoq.png)

# Basic
**REQUIRES ANTISTASI DEV DEPLOY**<br/>
ADDC allows users to have finer control over what ADD does.<br/>
It is a WinForms Application<br/>
[Download Latest Configurator.exe](https://github.com/CalebSerafin/Antistasi-Dev-Deploy/releases/latest)

# Controls and Fields
### Override Source Folder
Enable with the checkbox.<br/>
This changes where ADD will look for `A3-Antistasi` and `Map-Templates`.<br/>
Probably won't work with network drives or FTP servers.<br/>
Use the `...` button to select the folder or type it into the field.<br/>

### Override Output Folder
Enable with the checkbox.<br/>
This makes ADD put the output into the specified folder.<br/>
Probably won't work with network drives or FTP servers.<br/>
Use the `...` button to select the folder or type it into the field.<br/>

### Force Map-Template Filter
Checking this box will force ADD to use the list specified here.<br/>
NOTE: Same effect as `/f` on ADD.<br/>
Input a comma-separated list of template names without quotes into the field.<br/>
Or alternatively use the `...` button to select multiple Map-Template folders.<br/>
The Map-Templates specified do not include a path; as that is handled in Override Source Folder.<br/>

### Force Open Output Folder
This will cause ADD to open the folder when the Map-Templates are finished packing.<br/>
Might be helpful if you cannot locate it by hand.<br/>

### Force PBO
ADD will PBO all output templates.<br/>
NOTE: Same effect as `/p` on ADD.<br/>
Requires A3Tool:FileBank to be installed.<br/>

### Erase Registry Values
This will remove everything under `Computer\HKEY_CURRENT_USER\Software\Caleb Serafin\` in the registry. <br/>
All ADD settings will be reset.<br/>

### Apply
Will save settings to the registry.<br/>
`Computer\HKEY_CURRENT_USER\Software\Caleb Serafin\Arma 3 Dev Deploy\Antistasi Dev Deploy`<br/>

### Run ADD
Will save settings and execute Antistasi Dev Deploy from the last path it was found.<br/>
This path is stored in the registry:<br/>
`Computer\HKEY_CURRENT_USER\Software\Caleb Serafin\Arma 3 Dev Deploy\Antistasi Dev Deploy` Key:`ADD Last Path` (REG_SZ)<br/>

# Registry Foot Print:
![Registry Foot Print](https://i.imgur.com/WjyuX5G.png)