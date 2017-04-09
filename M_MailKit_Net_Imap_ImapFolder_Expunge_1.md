# ImapFolder.Expunge Method (CancellationToken)
 

Expunges the folder, permanently removing all messages marked for deletion.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override void Expunge(
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Implements
<a href="M_MailKit_IMailFolder_Expunge_1">IMailFolder.Expunge(CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_FolderNotOpenException">FolderNotOpenException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a> is not currently open in read-write mode.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException</a></td><td>The server replied with a NO or BAD response.</td></tr></table>

## Remarks

The `EXPUNGE` command permanently removes all messages in the folder that have the <a href="T_MailKit_MessageFlags">Deleted</a> flag set.

For more information about the `EXPUNGE` command, see <a href="https://tools.ietf.org/html/rfc3501#section-6.4.3">rfc3501</a>.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Normally, a <a href="E_MailKit_MailFolder_MessageExpunged">MessageExpunged</a> event will be emitted for each message that is expunged. However, if the IMAP server supports the QRESYNC extension and it has been enabled via the <a href="M_MailKit_Net_Imap_ImapClient_EnableQuickResync">EnableQuickResync(CancellationToken)</a> method, then the <a href="E_MailKit_MailFolder_MessagesVanished">MessagesVanished</a> event will be emitted rather than the <a href="E_MailKit_MailFolder_MessageExpunged">MessageExpunged</a> event.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder Class</a><br /><a href="Overload_MailKit_Net_Imap_ImapFolder_Expunge">Expunge Overload</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />