# UniqueId.TryParse Method (String, UInt32, UniqueId)
 

Attempt to parse a unique identifier.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static bool TryParse(
	string token,
	uint validity,
	out UniqueId uid
)
```


#### Parameters
&nbsp;<dl><dt>token</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The token to parse.</dd><dt>validity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The UIDVALIDITY value.</dd><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique identifier.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the unique identifier was successfully parsed; otherwise, `false.`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*token* is `null`.</td></tr></table>

## Remarks
Attempts to parse a unique identifier.

## See Also


#### Reference
<a href="T_MailKit_UniqueId">UniqueId Structure</a><br /><a href="Overload_MailKit_UniqueId_TryParse">TryParse Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />