# FolderRenamedEventArgs Constructor 
 

Initializes a new instance of the <a href="T_MailKit_FolderRenamedEventArgs">FolderRenamedEventArgs</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public FolderRenamedEventArgs(
	string oldName,
	string newName
)
```


#### Parameters
&nbsp;<dl><dt>oldName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The old name of the folder.</dd><dt>newName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The new name of the folder.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*oldName* is `null`.

-or-

*newName* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_FolderRenamedEventArgs">FolderRenamedEventArgs</a>.

## See Also


#### Reference
<a href="T_MailKit_FolderRenamedEventArgs">FolderRenamedEventArgs Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />