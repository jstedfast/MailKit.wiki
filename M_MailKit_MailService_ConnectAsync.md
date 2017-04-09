# MailService.ConnectAsync Method (String, Int32, SecureSocketOptions, CancellationToken)
 

Asynchronously establish a connection to the specified mail server.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public virtual Task ConnectAsync(
	string host,
	int port = 0,
	SecureSocketOptions options = SecureSocketOptions.Auto,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>host</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The host name to connect to.</dd><dt>port (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The port to connect to. If the specified port is `0`, then the default port will be used.</dd><dt>options (Optional)</dt><dd>Type: <a href="T_MailKit_Security_SecureSocketOptions">MailKit.Security.SecureSocketOptions</a><br />The secure socket options to when connecting.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

#### Implements
<a href="M_MailKit_IMailService_ConnectAsync">IMailService.ConnectAsync(String, Int32, SecureSocketOptions, CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*host* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*port* is not between `0` and `65535`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The *host* is a zero-length string.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_MailService">MailService</a> has been disposed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The <a href="T_MailKit_MailService">MailService</a> is already connected.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a></td><td>A socket error occurred trying to connect to the remote host.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_ProtocolException">ProtocolException</a></td><td>A protocol error occurred.</td></tr></table>

## Remarks
Asynchronously establishes a connection to the specified mail server.

## See Also


#### Reference
<a href="T_MailKit_MailService">MailService Class</a><br /><a href="Overload_MailKit_MailService_ConnectAsync">ConnectAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />