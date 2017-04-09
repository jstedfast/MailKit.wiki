# SaslMechanism.SaslPrep Method 
 

Prepares the user name or password string.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static string SaslPrep(
	string s
)
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string to prepare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The prepared string.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*s* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*s* contains prohibited characters.</td></tr></table>

## Remarks
Prepares a user name or password string according to the rules of rfc4013.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanism">SaslMechanism Class</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />