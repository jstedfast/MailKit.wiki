# SaslMechanism.IsSupported Method 
 

Determines if the specified SASL mechanism is supported by MailKit.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static bool IsSupported(
	string mechanism
)
```


#### Parameters
&nbsp;<dl><dt>mechanism</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the SASL mechanism.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the specified SASL mechanism is supported; otherwise, `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*mechanism* is `null`.</td></tr></table>

## Remarks
Use this method to make sure that a SASL mechanism is supported before calling <a href="M_MailKit_Security_SaslMechanism_Create">Create(String, Uri, ICredentials)</a>.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanism">SaslMechanism Class</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />