# MailStore.GetFolder Method (SpecialFolder)
 

Get the specified special folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public abstract IMailFolder GetFolder(
	SpecialFolder folder
)
```


#### Parameters
&nbsp;<dl><dt>folder</dt><dd>Type: <a href="T_MailKit_SpecialFolder">MailKit.SpecialFolder</a><br />The type of special folder.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_IMailFolder">IMailFolder</a><br />The folder if available; otherwise `null`.

#### Implements
<a href="M_MailKit_IMailStore_GetFolder_1">IMailStore.GetFolder(SpecialFolder)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*folder* is out of range.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_MailStore">MailStore</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_MailStore">MailStore</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_MailStore">MailStore</a> is not authenticated.</td></tr></table>

## Remarks
Not all mail stores support special folders. Each implementation should provide a way to determine if special folders are supported.

## See Also


#### Reference
<a href="T_MailKit_MailStore">MailStore Class</a><br /><a href="Overload_MailKit_MailStore_GetFolder">GetFolder Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />