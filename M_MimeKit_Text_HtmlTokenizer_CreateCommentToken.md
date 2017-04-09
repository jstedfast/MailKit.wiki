# HtmlTokenizer.CreateCommentToken Method 
 

Create an HTML comment token.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected virtual HtmlCommentToken CreateCommentToken(
	string comment,
	bool bogus = false
)
```


#### Parameters
&nbsp;<dl><dt>comment</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The comment.</dd><dt>bogus (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if the comment is bogus; otherwise, `false`.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Text_HtmlCommentToken">HtmlCommentToken</a><br />The HTML comment token.

## Remarks
Creates an HTML comment token.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlTokenizer">HtmlTokenizer Class</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />