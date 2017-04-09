# InternetAddressList.TryParse Method (ParserOptions, String, InternetAddressList)
 

Tries to parse the given text into a new <a href="T_MimeKit_InternetAddressList">InternetAddressList</a> instance.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static bool TryParse(
	ParserOptions options,
	string text,
	out InternetAddressList addresses
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options to use.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text.</dd><dt>addresses</dt><dd>Type: <a href="T_MimeKit_InternetAddressList">MimeKit.InternetAddressList</a><br />The parsed addresses.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the address list was successfully parsed, `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*text* is `null`.</td></tr></table>

## Remarks
Parses a list of addresses from the specified text.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="Overload_MimeKit_InternetAddressList_TryParse">TryParse Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />