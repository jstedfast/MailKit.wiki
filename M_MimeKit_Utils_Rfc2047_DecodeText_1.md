# Rfc2047.DecodeText Method (ParserOptions, Byte[], Int32, Int32)
 

Decodes unstructured text.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static string DecodeText(
	ParserOptions options,
	byte[] text,
	int startIndex,
	int count
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options to use.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The text to decode.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to decode.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The decoded text.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*text* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* and *count* do not specify a valid range in the byte array.</td></tr></table>

## Remarks
Decodes the unstructured text buffer starting at the given index and spanning across the specified number of bytes using the supplied parser options.

## See Also


#### Reference
<a href="T_MimeKit_Utils_Rfc2047">Rfc2047 Class</a><br /><a href="Overload_MimeKit_Utils_Rfc2047_DecodeText">DecodeText Overload</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />