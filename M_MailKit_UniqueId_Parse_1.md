# UniqueId.Parse Method (String, UInt32)
 

Parse a unique identifier.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static UniqueId Parse(
	string token,
	uint validity
)
```


#### Parameters
&nbsp;<dl><dt>token</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing the unique identifier.</dd><dt>validity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The UIDVALIDITY.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_UniqueId">UniqueId</a><br />The unique identifier.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*token* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>*token* is not in the correct format.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/41ktf3wy" target="_blank">OverflowException</a></td><td>The unique identifier is greater than <a href="F_MailKit_UniqueId_MaxValue">MaxValue</a>.</td></tr></table>

## Remarks
Parses a unique identifier.

## See Also


#### Reference
<a href="T_MailKit_UniqueId">UniqueId Structure</a><br /><a href="Overload_MailKit_UniqueId_Parse">Parse Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />