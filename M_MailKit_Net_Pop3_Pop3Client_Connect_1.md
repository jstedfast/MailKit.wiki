# Pop3Client.Connect Method (String, Int32, SecureSocketOptions, CancellationToken)
 

Establish a connection to the specified POP3 or POP3/S server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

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
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*host* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*port* is not between `0` and `65535`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The *host* is a zero-length string.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> has been disposed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> is already connected.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>*options* was set to <a href="T_MailKit_Security_SecureSocketOptions">StartTls</a> and the POP3 server does not support the STLS extension.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a></td><td>A socket error occurred trying to connect to the remote host.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Pop3_Pop3CommandException">Pop3CommandException</a></td><td>A POP3 command failed.</td></tr><tr><td><a href="T_MailKit_Net_Pop3_Pop3ProtocolException">Pop3ProtocolException</a></td><td>A POP3 protocol error occurred.</td></tr></table>

## Remarks

Establishes a connection to the specified POP3 or POP3/S server.

If the *port* has a value of `0`, then the *options* parameter is used to determine the default port to connect to. The default port used with <a href="T_MailKit_Security_SecureSocketOptions">SslOnConnect</a> is `995`. All other values will use a default port of `110`.

If the *options* has a value of <a href="T_MailKit_Security_SecureSocketOptions">Auto</a>, then the *port* is used to determine the default security options. If the *port* has a value of `995`, then the default options used will be <a href="T_MailKit_Security_SecureSocketOptions">SslOnConnect</a>. All other values will use <a href="T_MailKit_Security_SecureSocketOptions">StartTlsWhenAvailable</a>.

Once a connection is established, properties such as <a href="P_MailKit_Net_Pop3_Pop3Client_AuthenticationMechanisms">AuthenticationMechanisms</a> and <a href="P_MailKit_Net_Pop3_Pop3Client_Capabilities">Capabilities</a> will be populated.


## Examples

**C#**<br />
``` C#
public static void DownloadMessages ()
{
    using (var client = new Pop3Client ()) {
        client.Connect ("pop.gmail.com", 995, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        for (int i = 0; i < client.Count; i++) {
            var message = client.GetMessage (i);

            // write the message to a file
            message.WriteTo (string.Format ("{0}.msg", i));

            // mark the message for deletion
            client.DeleteMessage (i);
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client Class</a><br /><a href="Overload_MailKit_Net_Pop3_Pop3Client_Connect">Connect Overload</a><br /><a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />