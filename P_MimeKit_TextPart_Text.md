# TextPart.Text Property 
 

Gets the decoded text content.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string Text { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The text.

## Remarks

If the charset parameter on the <a href="P_MimeKit_MimeEntity_ContentType">ContentType</a> is set, it will be used in order to convert the raw content into unicode. If that fails or if the charset parameter is not set, iso-8859-1 will be used instead.

For more control, use <a href="M_MimeKit_TextPart_GetText_1">GetText(Encoding)</a> or <a href="M_MimeKit_TextPart_GetText">GetText(String)</a>.


## See Also


#### Reference
<a href="T_MimeKit_TextPart">TextPart Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />