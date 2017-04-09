# SaslMechanismDigestMd5.Challenge Method (Byte[], Int32, Int32)
 

Parses the server's challenge token and returns the next challenge response.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected override byte[] Challenge(
	byte[] token,
	int startIndex,
	int length
)
```


#### Parameters
&nbsp;<dl><dt>token</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The server's challenge token.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index into the token specifying where the server's challenge begins.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the server's challenge.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />The next challenge response.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The SASL mechanism is already authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>THe SASL mechanism does not support SASL-IR.</td></tr><tr><td><a href="T_MailKit_Security_SaslException">SaslException</a></td><td>An error has occurred while parsing the server's challenge token.</td></tr></table>

## Remarks
Parses the server's challenge token and returns the next challenge response.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanismDigestMd5">SaslMechanismDigestMd5 Class</a><br /><a href="Overload_MailKit_Security_SaslMechanismDigestMd5_Challenge">Challenge Overload</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />