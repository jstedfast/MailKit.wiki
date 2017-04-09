# Header.SetValue Method (FormatOptions, Encoding, String)
 

Sets the header value using the specified formatting options and character encoding.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void SetValue(
	FormatOptions format,
	Encoding encoding,
	string value
)
```


#### Parameters
&nbsp;<dl><dt>format</dt><dd>Type: <a href="T_MimeKit_FormatOptions">MimeKit.FormatOptions</a><br />The formatting options.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />A character encoding.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The header value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*format* is `null`.

-or-

*encoding* is `null`.

-or-

*value* is `null`.</td></tr></table>

## Remarks
When a particular charset is desired for encoding the header value according to the rules of rfc2047, this method should be used instead of the <a href="P_MimeKit_Header_Value">Value</a> setter.

## See Also


#### Reference
<a href="T_MimeKit_Header">Header Class</a><br /><a href="Overload_MimeKit_Header_SetValue">SetValue Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />