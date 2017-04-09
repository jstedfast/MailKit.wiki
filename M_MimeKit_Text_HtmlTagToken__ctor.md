# HtmlTagToken Constructor (String, Boolean)
 

Initializes a new instance of the <a href="T_MimeKit_Text_HtmlTagToken">HtmlTagToken</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public HtmlTagToken(
	string name,
	bool isEndTag
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the tag.</dd><dt>isEndTag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if the tag is an end tag; otherwise, `false`.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*name* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Text_HtmlTagToken">HtmlTagToken</a>.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlTagToken">HtmlTagToken Class</a><br /><a href="Overload_MimeKit_Text_HtmlTagToken__ctor">HtmlTagToken Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />