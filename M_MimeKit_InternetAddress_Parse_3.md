# InternetAddress.Parse Method (ParserOptions, String)
 

Parses the given text into a new <a href="T_MimeKit_InternetAddress">InternetAddress</a> instance.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static InternetAddress Parse(
	ParserOptions options,
	string text
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options to use.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_InternetAddress">InternetAddress</a><br />The parsed <a href="T_MimeKit_InternetAddress">InternetAddress</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*text* is `null`.</td></tr><tr><td><a href="T_MimeKit_ParseException">ParseException</a></td><td>*text* could not be parsed.</td></tr></table>

## Remarks
Parses a single <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> or <a href="T_MimeKit_GroupAddress">GroupAddress</a>. If the text contains more data, then parsing will fail.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddress">InternetAddress Class</a><br /><a href="Overload_MimeKit_InternetAddress_Parse">Parse Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />