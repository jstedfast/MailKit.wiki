# ContentType.Parse Method (ParserOptions, Byte[])
 

Parse the specified input buffer into a new instance of the <a href="T_MimeKit_ContentType">ContentType</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static ContentType Parse(
	ParserOptions options,
	byte[] buffer
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The input buffer.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_ContentType">ContentType</a><br />The parsed <a href="T_MimeKit_ContentType">ContentType</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*buffer* is `null`.</td></tr><tr><td><a href="T_MimeKit_ParseException">ParseException</a></td><td>The *buffer* could not be parsed.</td></tr></table>

## Remarks
Parses a Content-Type value from the specified buffer.

## See Also


#### Reference
<a href="T_MimeKit_ContentType">ContentType Class</a><br /><a href="Overload_MimeKit_ContentType_Parse">Parse Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />