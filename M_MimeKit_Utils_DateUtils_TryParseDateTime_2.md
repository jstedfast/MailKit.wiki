# DateUtils.TryParseDateTime Method (Byte[], Int32, Int32, DateTimeOffset)
 

**Note: This API is now obsolete.**

Tries to parse the given input buffer into a new <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> instance.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use TryParse (byte[] buffer, int startIndex, int length, out DateTimeOffset date) instead.")]
public static bool TryParseDateTime(
	byte[] buffer,
	int startIndex,
	int length,
	out DateTimeOffset date
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The input buffer.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the input buffer.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes in the input buffer to parse.</dd><dt>date</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />The parsed date.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the date was successfully parsed, `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* and *length* do not specify a valid range in the byte array.</td></tr></table>

## Remarks
Parses an rfc822 date and time from the supplied buffer starting at the given index and spanning across the specified number of bytes.

## See Also


#### Reference
<a href="T_MimeKit_Utils_DateUtils">DateUtils Class</a><br /><a href="Overload_MimeKit_Utils_DateUtils_TryParseDateTime">TryParseDateTime Overload</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />