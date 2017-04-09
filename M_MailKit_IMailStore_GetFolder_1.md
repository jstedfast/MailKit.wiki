# IMailStore.GetFolder Method (SpecialFolder)
 

Get the specified special folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
IMailFolder GetFolder(
	SpecialFolder folder
)
```


#### Parameters
&nbsp;<dl><dt>folder</dt><dd>Type: <a href="T_MailKit_SpecialFolder">MailKit.SpecialFolder</a><br />The type of special folder.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_IMailFolder">IMailFolder</a><br />The folder if available; otherwise `null`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*folder* is out of range.</td></tr></table>

## Remarks
Not all message stores support the concept of special folders, so this method may return `null`.

## See Also


#### Reference
<a href="T_MailKit_IMailStore">IMailStore Interface</a><br /><a href="Overload_MailKit_IMailStore_GetFolder">GetFolder Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />