# TextPart.GetText Method (Encoding)
 

Gets the decoded text content using the provided charset encoding to override the charset specified in the Content-Type parameters.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string GetText(
	Encoding encoding
)
```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The charset encoding to use.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The decoded text.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*encoding* is `null`.</td></tr></table>

## Remarks
Uses the provided charset encoding to convert the raw text content into a unicode string, overriding any charset specified in the Content-Type header.

## See Also


#### Reference
<a href="T_MimeKit_TextPart">TextPart Class</a><br /><a href="Overload_MimeKit_TextPart_GetText">GetText Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />