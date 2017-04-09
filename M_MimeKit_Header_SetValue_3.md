# Header.SetValue Method (Encoding, String)
 

Sets the header value using the specified character encoding.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void SetValue(
	Encoding encoding,
	string value
)
```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />A character encoding.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The header value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*encoding* is `null`.

-or-

*value* is `null`.</td></tr></table>

## Remarks
When a particular charset is desired for encoding the header value according to the rules of rfc2047, this method should be used instead of the <a href="P_MimeKit_Header_Value">Value</a> setter.

## See Also


#### Reference
<a href="T_MimeKit_Header">Header Class</a><br /><a href="Overload_MimeKit_Header_SetValue">SetValue Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />