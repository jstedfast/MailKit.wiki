# SecureSocketOptions Enumeration
 

Secure socket options.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public enum SecureSocketOptions
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.Security.SecureSocketOptions.None">**None**</td><td>0</td><td>No SSL or TLS encryption should be used.</td></tr><tr><td /><td target="F:MailKit.Security.SecureSocketOptions.Auto">**Auto**</td><td>1</td><td>Allow the <a href="T_MailKit_IMailService">IMailService</a> to decide which SSL or TLS options to use (default).</td></tr><tr><td /><td target="F:MailKit.Security.SecureSocketOptions.SslOnConnect">**SslOnConnect**</td><td>2</td><td>The connection should use SSL or TLS encryption immediately.</td></tr><tr><td /><td target="F:MailKit.Security.SecureSocketOptions.StartTls">**StartTls**</td><td>3</td><td>Elevates the connection to use TLS encryption immediately after reading the greeting and capabilities of the server. If the server does not support the STARTTLS extension, then the connection will fail and a <a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a> will be thrown.</td></tr><tr><td /><td target="F:MailKit.Security.SecureSocketOptions.StartTlsWhenAvailable">**StartTlsWhenAvailable**</td><td>4</td><td>Elevates the connection to use TLS encryption immediately after reading the greeting and capabilities of the server, but only if the server supports the STARTTLS extension.</td></tr></table>

## Remarks
Provides a way of specifying the SSL and/or TLS encryption that should be used for a connection.

## See Also


#### Reference
<a href="N_MailKit_Security">MailKit.Security Namespace</a><br />