# ImapFolder.Open Method (FolderAccess, UInt32, UInt64, IList(UniqueId), CancellationToken)
 

Opens the folder using the requested folder access.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override FolderAccess Open(
	FolderAccess access,
	uint uidValidity,
	ulong highestModSeq,
	IList<UniqueId> uids,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>access</dt><dd>Type: <a href="T_MailKit_FolderAccess">MailKit.FolderAccess</a><br />The requested folder access.</dd><dt>uidValidity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The last known <a href="P_MailKit_MailFolder_UidValidity">UidValidity</a> value.</dd><dt>highestModSeq</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The last known <a href="P_MailKit_MailFolder_HighestModSeq">HighestModSeq</a> value.</dd><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The last known list of unique message identifiers.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_FolderAccess">FolderAccess</a><br />The <a href="T_MailKit_FolderAccess">FolderAccess</a> state of the folder.

#### Implements
<a href="M_MailKit_IMailFolder_Open_1">IMailFolder.Open(FolderAccess, UInt32, UInt64, IList(UniqueId), CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*access* is not a valid value.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not authenticated.</td></tr><tr><td><a href="T_MailKit_FolderNotFoundException">FolderNotFoundException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a> does not exist.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The QRESYNC feature has not been enabled.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The IMAP server does not support the QRESYNC extension.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException</a></td><td>The server replied with a NO or BAD response.</td></tr></table>

## Remarks

This variant of the <a href="M_MailKit_Net_Imap_ImapFolder_Open">Open(FolderAccess, CancellationToken)</a> method is meant for quick resynchronization of the folder. Before calling this method, the <a href="M_MailKit_Net_Imap_ImapClient_EnableQuickResync">EnableQuickResync(CancellationToken)</a> method MUST be called.

You should also make sure to add listeners to the <a href="E_MailKit_MailFolder_MessagesVanished">MessagesVanished</a> and <a href="E_MailKit_MailFolder_MessageFlagsChanged">MessageFlagsChanged</a> events to get notifications of changes since the last time the folder was opened.


## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder Class</a><br /><a href="Overload_MailKit_Net_Imap_ImapFolder_Open">Open Overload</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />