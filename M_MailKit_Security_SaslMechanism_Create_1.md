# SaslMechanism.Create Method (String, Uri, Encoding, ICredentials)
 

Create an instance of the specified SASL mechanism using the uri and credentials.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static SaslMechanism Create(
	string mechanism,
	Uri uri,
	Encoding encoding,
	ICredentials credentials
)
```


#### Parameters
&nbsp;<dl><dt>mechanism</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the SASL mechanism.</dd><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">System.Uri</a><br />The URI of the service to authenticate against.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The text encoding to use for the credentials.</dd><dt>credentials</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7k673t9d" target="_blank">System.Net.ICredentials</a><br />The user's credentials.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Security_SaslMechanism">SaslMechanism</a><br />An instance of the requested SASL mechanism if supported; otherwise `null`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*mechanism* is `null`.

-or-

*uri* is `null`.

-or-

*encoding* is `null`.

-or-

*credentials* is `null`.</td></tr></table>

## Remarks
If unsure that a particular SASL mechanism is supported, you should first call <a href="M_MailKit_Security_SaslMechanism_IsSupported">IsSupported(String)</a>.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanism">SaslMechanism Class</a><br /><a href="Overload_MailKit_Security_SaslMechanism_Create">Create Overload</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />