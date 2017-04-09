# HtmlDataToken Constructor (HtmlTokenKind, String)
 

Initializes a new instance of the <a href="T_MimeKit_Text_HtmlDataToken">HtmlDataToken</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected HtmlDataToken(
	HtmlTokenKind kind,
	string data
)
```


#### Parameters
&nbsp;<dl><dt>kind</dt><dd>Type: <a href="T_MimeKit_Text_HtmlTokenKind">MimeKit.Text.HtmlTokenKind</a><br />The kind of character data.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The character data.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*kind* is not a valid <a href="T_MimeKit_Text_HtmlTokenKind">HtmlTokenKind</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*data* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Text_HtmlDataToken">HtmlDataToken</a>.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlDataToken">HtmlDataToken Class</a><br /><a href="Overload_MimeKit_Text_HtmlDataToken__ctor">HtmlDataToken Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />