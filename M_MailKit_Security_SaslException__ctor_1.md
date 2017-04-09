# SaslException Constructor (String, SaslErrorCode, String)
 

Initializes a new instance of the <a href="T_MailKit_Security_SaslException">SaslException</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public SaslException(
	string mechanism,
	SaslErrorCode code,
	string message
)
```


#### Parameters
&nbsp;<dl><dt>mechanism</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The SASL mechanism.</dd><dt>code</dt><dd>Type: <a href="T_MailKit_Security_SaslErrorCode">MailKit.Security.SaslErrorCode</a><br />The error code.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*mechanism* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_Security_SaslException">SaslException</a>.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslException">SaslException Class</a><br /><a href="Overload_MailKit_Security_SaslException__ctor">SaslException Overload</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />