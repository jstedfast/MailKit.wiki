# FolderNotOpenException Constructor (String, FolderAccess, String)
 

Initializes a new instance of the <a href="T_MailKit_FolderNotOpenException">FolderNotOpenException</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public FolderNotOpenException(
	string folderName,
	FolderAccess access,
	string message
)
```


#### Parameters
&nbsp;<dl><dt>folderName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The folder name.</dd><dt>access</dt><dd>Type: <a href="T_MailKit_FolderAccess">MailKit.FolderAccess</a><br />The minimum folder access required by the operation.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*folderName* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_FolderNotOpenException">FolderNotOpenException</a>.

## See Also


#### Reference
<a href="T_MailKit_FolderNotOpenException">FolderNotOpenException Class</a><br /><a href="Overload_MailKit_FolderNotOpenException__ctor">FolderNotOpenException Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />