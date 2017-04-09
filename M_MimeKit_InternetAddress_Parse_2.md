# InternetAddress.Parse Method (ParserOptions, Byte[], Int32, Int32)
 

Parses the given input buffer into a new <a href="T_MimeKit_InternetAddress">InternetAddress</a> instance.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static InternetAddress Parse(
	ParserOptions options,
	byte[] buffer,
	int startIndex,
	int length
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options to use.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The input buffer.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the input buffer.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes in the input buffer to parse.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_InternetAddress">InternetAddress</a><br />The parsed <a href="T_MimeKit_InternetAddress">InternetAddress</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* and *length* do not specify a valid range in the byte array.</td></tr><tr><td><a href="T_MimeKit_ParseException">ParseException</a></td><td>*buffer* could not be parsed.</td></tr></table>

## Remarks
Parses a single <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> or <a href="T_MimeKit_GroupAddress">GroupAddress</a>. If the buffer contains more data, then parsing will fail.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddress">InternetAddress Class</a><br /><a href="Overload_MimeKit_InternetAddress_Parse">Parse Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />