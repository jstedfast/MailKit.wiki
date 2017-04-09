# FolderNamespace Constructor 
 

Initializes a new instance of the <a href="T_MailKit_FolderNamespace">FolderNamespace</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public FolderNamespace(
	char directorySeparator,
	string path
)
```


#### Parameters
&nbsp;<dl><dt>directorySeparator</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />The directory separator.</dd><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The folder path.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*path* is `null`.</td></tr></table>

## Remarks
Creates a new folder namespace.

## See Also


#### Reference
<a href="T_MailKit_FolderNamespace">FolderNamespace Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />