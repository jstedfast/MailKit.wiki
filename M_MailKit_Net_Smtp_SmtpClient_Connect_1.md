# SmtpClient.Connect Method (String, Int32, SecureSocketOptions, CancellationToken)
 

Establishes a connection to the specified SMTP or SMTP/S server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override void Connect(
	string host,
	int port = 0,
	SecureSocketOptions options = SecureSocketOptions.Auto,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>host</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The host name to connect to.</dd><dt>port (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The port to connect to. If the specified port is `0`, then the default port will be used.</dd><dt>options (Optional)</dt><dd>Type: <a href="T_MailKit_Security_SecureSocketOptions">MailKit.Security.SecureSocketOptions</a><br />The secure socket options to when connecting.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Implements
<a href="M_MailKit_IMailService_Connect">IMailService.Connect(String, Int32, SecureSocketOptions, CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*host* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*port* is not between `0` and `65535`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The *host* is a zero-length string.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient</a> has been disposed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The <a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient</a> is already connected.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>*options* was set to <a href="T_MailKit_Security_SecureSocketOptions">StartTls</a> and the SMTP server does not support the STARTTLS extension.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a></td><td>A socket error occurred trying to connect to the remote host.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Smtp_SmtpCommandException">SmtpCommandException</a></td><td>An SMTP command failed.</td></tr><tr><td><a href="T_MailKit_Net_Smtp_SmtpProtocolException">SmtpProtocolException</a></td><td>An SMTP protocol error occurred.</td></tr></table>

## Remarks

Establishes a connection to the specified SMTP or SMTP/S server.

If the *port* has a value of `0`, then the *options* parameter is used to determine the default port to connect to. The default port used with <a href="T_MailKit_Security_SecureSocketOptions">SslOnConnect</a> is `465`. All other values will use a default port of `25`.

If the *options* has a value of <a href="T_MailKit_Security_SecureSocketOptions">Auto</a>, then the *port* is used to determine the default security options. If the *port* has a value of `465`, then the default options used will be <a href="T_MailKit_Security_SecureSocketOptions">SslOnConnect</a>. All other values will use <a href="T_MailKit_Security_SecureSocketOptions">StartTlsWhenAvailable</a>.

Once a connection is established, properties such as <a href="P_MailKit_Net_Smtp_SmtpClient_AuthenticationMechanisms">AuthenticationMechanisms</a> and <a href="P_MailKit_Net_Smtp_SmtpClient_Capabilities">Capabilities</a> will be populated.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>The connection established by any of the <a href="Overload_MailKit_Net_Smtp_SmtpClient_Connect.htm">Connect</a> methods may be re-used if an application wishes to send multiple messages to the same SMTP server. Since connecting and authenticating can be expensive operations, re-using a connection can significantly improve performance when sending a large number of messages to the same SMTP server over a short period of time.</td></tr></table>

## Examples

**C#**<br />
``` C#
public static void SendMessage (MimeMessage message)
{
    using (var client = new SmtpClient ()) {
        client.Connect ("smtp.gmail.com", 465, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        client.Send (message);

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient Class</a><br /><a href="Overload_MailKit_Net_Smtp_SmtpClient_Connect">Connect Overload</a><br /><a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />