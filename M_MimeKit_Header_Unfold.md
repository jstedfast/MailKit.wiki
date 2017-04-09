# Header.Unfold Method 
 

Unfold the specified header value.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static string Unfold(
	string text
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The header text.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The unfolded header value.

## Remarks
Unfolds the header value so that it becomes suitable for display. Since <a href="P_MimeKit_Header_Value">Value</a> is already unfolded, this method is really only needed when working with raw header strings.

## See Also


#### Reference
<a href="T_MimeKit_Header">Header Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />