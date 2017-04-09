# HtmlTagToken Constructor (String, IEnumerable(HtmlAttribute), Boolean)
 

Initializes a new instance of the <a href="T_MimeKit_Text_HtmlTagToken">HtmlTagToken</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public HtmlTagToken(
	string name,
	IEnumerable<HtmlAttribute> attributes,
	bool isEmptyElement
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the tag.</dd><dt>attributes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_Text_HtmlAttribute">HtmlAttribute</a>)<br />The attributes.</dd><dt>isEmptyElement</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if the tag is an empty element; otherwise, `false`.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*name* is `null`.

-or-

*attributes* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Text_HtmlTagToken">HtmlTagToken</a>.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlTagToken">HtmlTagToken Class</a><br /><a href="Overload_MimeKit_Text_HtmlTagToken__ctor">HtmlTagToken Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />