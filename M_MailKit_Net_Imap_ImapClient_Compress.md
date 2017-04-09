# ImapClient.Compress Method 
 

Enable compression over the IMAP connection.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public void Compress(
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not connected.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Compression must be enabled before a folder has been selected.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException</a></td><td>The server replied to the COMPRESS command with a NO or BAD response.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a></td><td>An IMAP protocol error occurred.</td></tr></table>

## Remarks

Enables compression over the IMAP connection.

If the IMAP server supports the <a href="T_MailKit_Net_Imap_ImapCapabilities">Compress</a> extension, it is possible at any point after connecting to enable compression to reduce network bandwidth usage. Ideally, this method should be called before authenticating.


## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapClient">ImapClient Class</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />