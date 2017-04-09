# TextPart.IsPlain Property 
 

Gets whether or not this text part contains plain text.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool IsPlain { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the text is html; otherwise, `false`.

## Remarks
Checks whether or not the text part's Content-Type is `text/plain`.

## See Also


#### Reference
<a href="T_MimeKit_TextPart">TextPart Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />