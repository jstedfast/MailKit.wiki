# HtmlTokenizer.DecodeCharacterReferences Property 
 

Get or set whether or not the tokenizer should decode character references.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool DecodeCharacterReferences { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if character references should be decoded; otherwise, `false`.

## Remarks

Gets or sets whether or not the tokenizer should decode character references.

Character references in attribute values will still be decoded even if this value is set to `false`.


## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlTokenizer">HtmlTokenizer Class</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />