# TextPart.SetText Method (Encoding, String)
 

Sets the text content and the charset parameter in the Content-Type header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void SetText(
	Encoding encoding,
	string text
)
```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The charset encoding.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text content.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*encoding* is `null`.

-or-

*text* is `null`.</td></tr></table>

## Remarks
This method is similar to setting the <a href="P_MimeKit_TextPart_Text">Text</a> property, but allows specifying a charset encoding to use. Also updates the <a href="P_MimeKit_ContentType_Charset">Charset</a> property.

## See Also


#### Reference
<a href="T_MimeKit_TextPart">TextPart Class</a><br /><a href="Overload_MimeKit_TextPart_SetText">SetText Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />