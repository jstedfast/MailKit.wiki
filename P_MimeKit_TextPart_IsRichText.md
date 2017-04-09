# TextPart.IsRichText Property 
 

Gets whether or not this text part contains RTF.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool IsRichText { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the text is RTF; otherwise, `false`.

## Remarks
Checks whether or not the text part's Content-Type is `text/rtf`.

## See Also


#### Reference
<a href="T_MimeKit_TextPart">TextPart Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />