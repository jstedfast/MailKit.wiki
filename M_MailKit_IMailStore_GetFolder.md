# IMailStore.GetFolder Method (FolderNamespace)
 

Get the folder for the specified namespace.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
IMailFolder GetFolder(
	FolderNamespace namespace
)
```


#### Parameters
&nbsp;<dl><dt>namespace</dt><dd>Type: <a href="T_MailKit_FolderNamespace">MailKit.FolderNamespace</a><br />The namespace.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_IMailFolder">IMailFolder</a><br />The folder.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*namespace* is `null`.</td></tr><tr><td><a href="T_MailKit_FolderNotFoundException">FolderNotFoundException</a></td><td>The folder could not be found.</td></tr></table>

## Remarks
The main reason to get the toplevel folder in a namespace is to list its child folders.

## See Also


#### Reference
<a href="T_MailKit_IMailStore">IMailStore Interface</a><br /><a href="Overload_MailKit_IMailStore_GetFolder">GetFolder Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />