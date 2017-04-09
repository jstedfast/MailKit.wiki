# InternetAddressList.TryParse Method (ParserOptions, Byte[], Int32, Int32, InternetAddressList)
 

Tries to parse the given input buffer into a new <a href="T_MimeKit_InternetAddressList">InternetAddressList</a> instance.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static bool TryParse(
	ParserOptions options,
	byte[] buffer,
	int startIndex,
	int length,
	out InternetAddressList addresses
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options to use.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The input buffer.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the input buffer.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes in the input buffer to parse.</dd><dt>addresses</dt><dd>Type: <a href="T_MimeKit_InternetAddressList">MimeKit.InternetAddressList</a><br />The parsed addresses.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the address list was successfully parsed, `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* and *length* do not specify a valid range in the byte array.</td></tr></table>

## Remarks
Parses a list of addresses from the supplied buffer starting at the given index and spanning across the specified number of bytes.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="Overload_MimeKit_InternetAddressList_TryParse">TryParse Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />