# HtmlTokenizer.CreateTagToken Method 
 

Create an HTML tag token.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected virtual HtmlTagToken CreateTagToken(
	string name,
	bool isEndTag = false
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The tag name.</dd><dt>isEndTag (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if the tag is an end tag; otherwise, `false`.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Text_HtmlTagToken">HtmlTagToken</a><br />The HTML tag token.

## Remarks
Creates an HTML tag token.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlTokenizer">HtmlTokenizer Class</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />