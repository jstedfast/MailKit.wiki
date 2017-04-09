# SaslMechanismScramSha256 Constructor 
 

Initializes a new instance of the <a href="T_MailKit_Security_SaslMechanismScramSha256">SaslMechanismScramSha256</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public SaslMechanismScramSha256(
	Uri uri,
	ICredentials credentials
)
```


#### Parameters
&nbsp;<dl><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">System.Uri</a><br />The URI of the service.</dd><dt>credentials</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7k673t9d" target="_blank">System.Net.ICredentials</a><br />The user's credentials.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*uri* is `null`.

-or-

*credentials* is `null`.</td></tr></table>

## Remarks
Creates a new SCRAM-SHA-256 SASL context.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanismScramSha256">SaslMechanismScramSha256 Class</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />