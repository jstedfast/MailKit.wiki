# ImapFolder.Create Method (String, IEnumerable(SpecialFolder), CancellationToken)
 

Creates a new subfolder with the given name.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override IMailFolder Create(
	string name,
	IEnumerable<SpecialFolder> specialUses,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the folder to create.</dd><dt>specialUses</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MailKit_SpecialFolder">SpecialFolder</a>)<br />A list of special uses for the folder being created.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_IMailFolder">IMailFolder</a><br />The created folder.

#### Implements
<a href="M_MailKit_IMailFolder_Create_2">IMailFolder.Create(String, IEnumerable(SpecialFolder), CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*name* is `null`.

-or-

*specialUses* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*name* is empty.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The <a href="P_MailKit_MailFolder_DirectorySeparator">DirectorySeparator</a> is nil, and thus child folders cannot be created.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The IMAP server does not support the CREATE-SPECIAL-USE extension.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException</a></td><td>The server replied with a NO or BAD response.</td></tr></table>

## Remarks
Creates a new subfolder with the given name.

## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder Class</a><br /><a href="Overload_MailKit_Net_Imap_ImapFolder_Create">Create Overload</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />