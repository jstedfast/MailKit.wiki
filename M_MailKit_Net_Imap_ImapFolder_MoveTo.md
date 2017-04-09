# ImapFolder.MoveTo Method (IList(UniqueId), IMailFolder, CancellationToken)
 

Move the specified messages to the destination folder.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override UniqueIdMap MoveTo(
	IList<UniqueId> uids,
	IMailFolder destination,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The UIDs of the messages to move.</dd><dt>destination</dt><dd>Type: <a href="T_MailKit_IMailFolder">MailKit.IMailFolder</a><br />The destination folder.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_UniqueIdMap">UniqueIdMap</a><br />The UID mapping of the messages in the destination folder, if available; otherwise an empty mapping.

#### Implements
<a href="M_MailKit_IMailFolder_MoveTo_1">IMailFolder.MoveTo(IList(UniqueId), IMailFolder, CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*uids* is `null`.

-or-

*destination* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*uids* is empty.

-or-

One or more of the *uids* is invalid.

-or-

The destination folder does not belong to the <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not authenticated.</td></tr><tr><td><a href="T_MailKit_FolderNotFoundException">FolderNotFoundException</a></td><td>*destination* does not exist.</td></tr><tr><td><a href="T_MailKit_FolderNotOpenException">FolderNotOpenException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a> is not currently open in read-write mode.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException</a></td><td>The server replied with a NO or BAD response.</td></tr></table>

## Remarks

Moves the specified messages to the destination folder.

If the IMAP server supports the MOVE extension (check the <a href="P_MailKit_Net_Imap_ImapClient_Capabilities">Capabilities</a> property for the <a href="T_MailKit_Net_Imap_ImapCapabilities">Move</a> flag), then this operation will be atomic. Otherwise, MailKit implements this by first copying the messages to the destination folder, then marking them for deletion in the originating folder, and finally expunging them (see <a href="M_MailKit_Net_Imap_ImapFolder_Expunge">Expunge(IList(UniqueId), CancellationToken)</a> for more information about how a subset of messages are expunged). Since the server could disconnect at any point between those 3 (or more) commands, it is advisable for clients to implement their own logic for moving messages when the IMAP server does not support the MOVE command in order to better handle spontanious server disconnects and other error conditions.


## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder Class</a><br /><a href="Overload_MailKit_Net_Imap_ImapFolder_MoveTo">MoveTo Overload</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />