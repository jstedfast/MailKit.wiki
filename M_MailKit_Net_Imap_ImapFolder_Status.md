# ImapFolder.Status Method 
 

Updates the values of the specified items.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override void Status(
	StatusItems items,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="T_MailKit_StatusItems">MailKit.StatusItems</a><br />The items to update.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Implements
<a href="M_MailKit_IMailFolder_Status">IMailFolder.Status(StatusItems, CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not authenticated.</td></tr><tr><td><a href="T_MailKit_FolderNotFoundException">FolderNotFoundException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a> does not exist.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The IMAP server does not support the STATUS command.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a></td><td>The server's response contained unexpected tokens.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException</a></td><td>The server replied with a NO or BAD response.</td></tr></table>

## Remarks

Updates the values of the specified items.

The Status(StatusItems, CancellationToken) method MUST NOT be used on a folder that is already in the opened state. Instead, other ways of getting the desired information should be used.

For example, a common use for the Status(StatusItems, CancellationToken) method is to get the number of unread messages in the folder. When the folder is open, however, it is possible to use the <a href="M_MailKit_Net_Imap_ImapFolder_Search_1">Search(SearchQuery, CancellationToken)</a> method to query for the list of unread messages.

For more information about the `STATUS` command, see <a href="https://tools.ietf.org/html/rfc3501#section-6.3.10">rfc3501</a>.


## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder Class</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />