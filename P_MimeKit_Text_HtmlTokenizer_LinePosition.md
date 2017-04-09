# HtmlTokenizer.LinePosition Property 
 

Gets the current line position.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public int LinePosition { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The current line number.

## Remarks

This property is most commonly used for error reporting, but can be called at any time. The starting value for this property is `1`.

Combined with <a href="P_MimeKit_Text_HtmlTokenizer_LineNumber">LineNumber</a>, a value of `1,1` indicates the start of the document.


## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlTokenizer">HtmlTokenizer Class</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />