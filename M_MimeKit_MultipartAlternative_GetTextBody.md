# MultipartAlternative.GetTextBody Method 
 

Get the text body in the specified format.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string GetTextBody(
	TextFormat format
)
```


#### Parameters
&nbsp;<dl><dt>format</dt><dd>Type: <a href="T_MimeKit_Text_TextFormat">MimeKit.Text.TextFormat</a><br />The desired text format.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The text body in the desired format if it exists; otherwise, `null`.

## Remarks
Gets the text body in the specified format, if it exists.

## See Also


#### Reference
<a href="T_MimeKit_MultipartAlternative">MultipartAlternative Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />