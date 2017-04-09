# SaslMechanismLogin Constructor (Uri, Encoding, ICredentials)
 

Initializes a new instance of the <a href="T_MailKit_Security_SaslMechanismLogin">SaslMechanismLogin</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public SaslMechanismLogin(
	Uri uri,
	Encoding encoding,
	ICredentials credentials
)
```


#### Parameters
&nbsp;<dl><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">System.Uri</a><br />The URI of the service.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The encoding to use for the user's credentials.</dd><dt>credentials</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7k673t9d" target="_blank">System.Net.ICredentials</a><br />The user's credentials.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*uri* is `null`.

-or-

*encoding* is `null`.

-or-

*credentials* is `null`.</td></tr></table>

## Remarks
Creates a new LOGIN SASL context.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanismLogin">SaslMechanismLogin Class</a><br /><a href="Overload_MailKit_Security_SaslMechanismLogin__ctor">SaslMechanismLogin Overload</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />