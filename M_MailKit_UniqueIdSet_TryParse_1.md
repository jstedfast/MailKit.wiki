# UniqueIdSet.TryParse Method (String, UInt32, UniqueIdSet)
 

Attempt to parse the specified token as a set of unique identifiers.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static bool TryParse(
	string token,
	uint validity,
	out UniqueIdSet uids
)
```


#### Parameters
&nbsp;<dl><dt>token</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The token containing the set of unique identifiers.</dd><dt>validity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The UIDVALIDITY value.</dd><dt>uids</dt><dd>Type: <a href="T_MailKit_UniqueIdSet">MailKit.UniqueIdSet</a><br />The set of unique identifiers.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the set of unique identifiers were successfully parsed; otherwise, `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*token* is `null`.</td></tr></table>

## Remarks
Attempts to parse the specified token as a set of unique identifiers.

## See Also


#### Reference
<a href="T_MailKit_UniqueIdSet">UniqueIdSet Class</a><br /><a href="Overload_MailKit_UniqueIdSet_TryParse">TryParse Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />