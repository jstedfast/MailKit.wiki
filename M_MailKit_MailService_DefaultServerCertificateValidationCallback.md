# MailService.DefaultServerCertificateValidationCallback Method 
 

The default server certificate validation callback used when connecting via SSL or TLS.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static bool DefaultServerCertificateValidationCallback(
	Object sender,
	X509Certificate certificate,
	X509Chain chain,
	SslPolicyErrors sslPolicyErrors
)
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The object that is connecting via SSL or TLS.</dd><dt>certificate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">System.Security.Cryptography.X509Certificates.X509Certificate</a><br />The server's SSL certificate.</dd><dt>chain</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9bys9et1" target="_blank">System.Security.Cryptography.X509Certificates.X509Chain</a><br />The server's SSL certificate chain.</dd><dt>sslPolicyErrors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">System.Net.Security.SslPolicyErrors</a><br />The SSL policy errors.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the certificate is deemed valid; otherwise, `false`.

## Remarks

The default server certificate validation callback considers self-signed certificates to be valid so long as the only error in the certificate chain is an untrusted root.
&nbsp;<table><tr><th>![Security Note](media/AlertSecurity.png) Security Note</th></tr><tr><td>It should be noted that self-signed certificates may be an indication of a man-in-the-middle (MITM) attack and so it is recommended that the client implement a custom server certificate validation callback that presents the certificate to the user in some way, allowing the user to confirm or deny its validity.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_MailService">MailService Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />