# ImapFolder.Expunge Method (IList(UniqueId), CancellationToken)
 

Expunge the specified uids, permanently removing them from the folder.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override void Expunge(
	IList<UniqueId> uids,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The message uids.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Implements
<a href="M_MailKit_IMailFolder_Expunge">IMailFolder.Expunge(IList(UniqueId), CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*uids* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>One or more of the *uids* is invalid.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not authenticated.</td></tr><tr><td><a href="T_MailKit_FolderNotOpenException">FolderNotOpenException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a> is not currently open in read-write mode.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException</a></td><td>The server replied with a NO or BAD response.</td></tr></table>

## Remarks

Expunges the specified uids, permanently removing them from the folder.

If the IMAP server supports the UIDPLUS extension (check the <a href="P_MailKit_Net_Imap_ImapClient_Capabilities">Capabilities</a> for the <a href="T_MailKit_Net_Imap_ImapCapabilities">UidPlus</a> flag), then this operation is atomic. Otherwise, MailKit implements this operation by first searching for the full list of message uids in the folder that are marked for deletion, unmarking the set of message uids that are not within the specified list of uids to be be expunged, expunging the folder (thus expunging the requested uids), and finally restoring the deleted flag on the collection of message uids that were originally marked for deletion that were not included in the list of uids provided. For this reason, it is advisable for clients that wish to maintain state to implement this themselves when the IMAP server does not support the UIDPLUS extension.

For more information about the `UID EXPUNGE` command, see <a href="https://tools.ietf.org/html/rfc4315#section-2.1">rfc4315</a>.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Normally, a <a href="E_MailKit_MailFolder_MessageExpunged">MessageExpunged</a> event will be emitted for each message that is expunged. However, if the IMAP server supports the QRESYNC extension and it has been enabled via the <a href="M_MailKit_Net_Imap_ImapClient_EnableQuickResync">EnableQuickResync(CancellationToken)</a> method, then the <a href="E_MailKit_MailFolder_MessagesVanished">MessagesVanished</a> event will be emitted rather than the <a href="E_MailKit_MailFolder_MessageExpunged">MessageExpunged</a> event.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder Class</a><br /><a href="Overload_MailKit_Net_Imap_ImapFolder_Expunge">Expunge Overload</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />