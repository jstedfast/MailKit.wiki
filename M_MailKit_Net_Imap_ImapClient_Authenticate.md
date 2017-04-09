# ImapClient.Authenticate Method (Encoding, ICredentials, CancellationToken)
 

Authenticate using the supplied credentials.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override void Authenticate(
	Encoding encoding,
	ICredentials credentials,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The text encoding to use for the user's credentials.</dd><dt>credentials</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7k673t9d" target="_blank">System.Net.ICredentials</a><br />The user's credentials.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Implements
<a href="M_MailKit_IMailService_Authenticate_2">IMailService.Authenticate(Encoding, ICredentials, CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*encoding* is `null`.

-or-

*credentials* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not connected.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is already authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="T_MailKit_Security_AuthenticationException">AuthenticationException</a></td><td>Authentication using the supplied credentials has failed.</td></tr><tr><td><a href="T_MailKit_Security_SaslException">SaslException</a></td><td>A SASL authentication error occurred.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a></td><td>An IMAP protocol error occurred.</td></tr></table>

## Remarks

If the IMAP server supports one or more SASL authentication mechanisms, then the SASL mechanisms that both the client and server support are tried in order of greatest security to weakest security. Once a SASL authentication mechanism is found that both client and server support, the credentials are used to authenticate.

If the server does not support SASL or if no common SASL mechanisms can be found, then LOGIN command is used as a fallback.
&nbsp;<table><tr><th>![Tip](media/AlertNote.png) Tip</th></tr><tr><td>To prevent the usage of certain authentication mechanisms, simply remove them from the <a href="P_MailKit_Net_Imap_ImapClient_AuthenticationMechanisms">AuthenticationMechanisms</a> hash set before calling this method.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapClient">ImapClient Class</a><br /><a href="Overload_MailKit_Net_Imap_ImapClient_Authenticate">Authenticate Overload</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />