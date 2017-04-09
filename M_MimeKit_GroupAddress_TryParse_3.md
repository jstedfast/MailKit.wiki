# GroupAddress.TryParse Method (ParserOptions, String, GroupAddress)
 

Tries to parse the given text into a new <a href="T_MimeKit_GroupAddress">GroupAddress</a> instance.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static bool TryParse(
	ParserOptions options,
	string text,
	out GroupAddress group
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options to use.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text.</dd><dt>group</dt><dd>Type: <a href="T_MimeKit_GroupAddress">MimeKit.GroupAddress</a><br />The parsed group address.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the address was successfully parsed, `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*text* is `null`.</td></tr></table>

## Remarks
Parses a single <a href="T_MimeKit_GroupAddress">GroupAddress</a>. If the address is not a group address or there is more than a single group address, then parsing will fail.

## See Also


#### Reference
<a href="T_MimeKit_GroupAddress">GroupAddress Class</a><br /><a href="Overload_MimeKit_GroupAddress_TryParse">TryParse Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />