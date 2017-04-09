# UniqueIdRange.TryParse Method (String, UInt32, UniqueIdRange)
 

Attempt to parse a unique identifier range.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static bool TryParse(
	string token,
	uint validity,
	out UniqueIdRange range
)
```


#### Parameters
&nbsp;<dl><dt>token</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The token to parse.</dd><dt>validity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The UIDVALIDITY value.</dd><dt>range</dt><dd>Type: <a href="T_MailKit_UniqueIdRange">MailKit.UniqueIdRange</a><br />The unique identifier range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the unique identifier range was successfully parsed; otherwise, `false.`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*token* is `null`.</td></tr></table>

## Remarks
Attempts to parse a unique identifier range.

## See Also


#### Reference
<a href="T_MailKit_UniqueIdRange">UniqueIdRange Class</a><br /><a href="Overload_MailKit_UniqueIdRange_TryParse">TryParse Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />