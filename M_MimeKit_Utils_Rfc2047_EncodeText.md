# Rfc2047.EncodeText Method (FormatOptions, Encoding, String)
 

Encodes the unstructured text.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static byte[] EncodeText(
	FormatOptions options,
	Encoding charset,
	string text
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_FormatOptions">MimeKit.FormatOptions</a><br />The formatting options</dd><dt>charset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The charset encoding.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to encode.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />The encoded text.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*charset* is `null`.

-or-

*text* is `null`.</td></tr></table>

## Remarks
Encodes the unstructured text according to the rules of rfc2047 using the specified charset encoding and formatting options.

## See Also


#### Reference
<a href="T_MimeKit_Utils_Rfc2047">Rfc2047 Class</a><br /><a href="Overload_MimeKit_Utils_Rfc2047_EncodeText">EncodeText Overload</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />