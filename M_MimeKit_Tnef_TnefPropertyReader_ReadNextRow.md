# TnefPropertyReader.ReadNextRow Method 
 

Advances to the next table row of properties.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool ReadNextRow()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if there is another row available to be read; otherwise `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MimeKit_Tnef_TnefException">TnefException</a></td><td>The TNEF data is corrupt or invalid.</td></tr></table>

## Remarks
Advances to the next table row of properties.

## See Also


#### Reference
<a href="T_MimeKit_Tnef_TnefPropertyReader">TnefPropertyReader Class</a><br /><a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />