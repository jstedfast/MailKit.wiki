# SaslMechanismScramBase Constructor (Uri, ICredentials, String)
 

Initializes a new instance of the <a href="T_MailKit_Security_SaslMechanismScramBase">SaslMechanismScramBase</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected SaslMechanismScramBase(
	Uri uri,
	ICredentials credentials,
	string entropy
)
```


#### Parameters
&nbsp;<dl><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">System.Uri</a><br />The URI of the service.</dd><dt>credentials</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7k673t9d" target="_blank">System.Net.ICredentials</a><br />The user's credentials.</dd><dt>entropy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Random characters to act as the cnonce token.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*uri* is `null`.

-or-

*credentials* is `null`.</td></tr></table>

## Remarks
Creates a new SCRAM-based SASL context.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanismScramBase">SaslMechanismScramBase Class</a><br /><a href="Overload_MailKit_Security_SaslMechanismScramBase__ctor">SaslMechanismScramBase Overload</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />