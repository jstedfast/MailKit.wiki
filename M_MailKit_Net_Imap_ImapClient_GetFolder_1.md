# ImapClient.GetFolder Method (SpecialFolder)
 

Get the specified special folder.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override IMailFolder GetFolder(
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
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*folder* is out of range.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The IMAP server does not support the SPECIAL-USE nor XLIST extensions.</td></tr></table>

## Remarks
Not all IMAP servers support special folders. Only IMAP servers supporting the <a href="T_MailKit_Net_Imap_ImapCapabilities">SpecialUse</a> or <a href="T_MailKit_Net_Imap_ImapCapabilities">XList</a> extensions may have special folders.

## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapClient">ImapClient Class</a><br /><a href="Overload_MailKit_Net_Imap_ImapClient_GetFolder">GetFolder Overload</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />