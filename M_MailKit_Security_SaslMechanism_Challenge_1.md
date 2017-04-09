# SaslMechanism.Challenge Method (String)
 

Decodes the base64-encoded server challenge and returns the next challenge response encoded in base64.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public string Challenge(
	string token
)
```


#### Parameters
&nbsp;<dl><dt>token</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The server's base64-encoded challenge token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The next base64-encoded challenge response.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The SASL mechanism is already authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>THe SASL mechanism does not support SASL-IR.</td></tr><tr><td><a href="T_MailKit_Security_SaslException">SaslException</a></td><td>An error has occurred while parsing the server's challenge token.</td></tr></table>

## Remarks
Decodes the base64-encoded server challenge and returns the next challenge response encoded in base64.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanism">SaslMechanism Class</a><br /><a href="Overload_MailKit_Security_SaslMechanism_Challenge">Challenge Overload</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />